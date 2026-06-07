<script>
  import {
    Download,
    Pause,
    Play,
    Plus,
    Trash2,
  } from "@lucide/svelte";
  import { onMount } from "svelte";

  const PORTRAIT_RATIO = 9 / 16;
  const ANCHOR_TIME_TOLERANCE = 0.05;
  const EXPORT_WIDTH = 1080;
  const EXPORT_HEIGHT = 1920;

  let viewerElement;
  let videoStageElement;
  let timelineElement;
  let videoElement;
  let sourceVideoFile = null;
  let videoUrl = "";
  let fileName = "";
  let fileSize = "";
  let duration = 0;
  let currentTime = 0;
  let isPlaying = false;
  let videoWidth = 0;
  let videoHeight = 0;
  let viewerWidth = 0;
  let viewerHeight = 0;
  let cropProgress = 0.5;
  let cropDragOffset = 0;
  let isDraggingCrop = false;
  let isScrubbingTimeline = false;
  let anchors = [];
  let selectedAnchorId = null;
  let playbackFrameRequest = null;
  let isExporting = false;
  let exportProgress = 0;
  let exportMessage = "";
  let ffmpegInstance = null;
  let ffmpegLoaded = false;

  $: sourceRatio = videoWidth && videoHeight ? videoWidth / videoHeight : 16 / 9;
  $: viewerRatio = viewerWidth && viewerHeight ? viewerWidth / viewerHeight : 16 / 9;
  $: fitVideoByHeight = viewerRatio > sourceRatio;
  $: videoDisplayWidth =
    videoWidth && viewerWidth && viewerHeight
      ? Math.floor(fitVideoByHeight ? viewerHeight * sourceRatio : viewerWidth)
      : undefined;
  $: videoDisplayHeight =
    videoHeight && viewerWidth && viewerHeight
      ? Math.floor(fitVideoByHeight ? viewerHeight : viewerWidth / sourceRatio)
      : undefined;
  $: videoStyle =
    videoDisplayWidth && videoDisplayHeight
      ? `width: ${videoDisplayWidth}px; height: ${videoDisplayHeight}px;`
      : "";
  $: videoStageStyle =
    videoDisplayWidth && videoDisplayHeight
      ? `width: ${videoDisplayWidth}px; height: ${videoDisplayHeight}px;`
      : "";
  $: cropFrameWidth =
    videoDisplayWidth && videoDisplayHeight
      ? Math.min(videoDisplayWidth, Math.floor(videoDisplayHeight * PORTRAIT_RATIO))
      : 0;
  $: maxCropX = Math.max(0, (videoDisplayWidth || 0) - cropFrameWidth);
  $: cropFrameX = Math.round(maxCropX * cropProgress);
  $: cropFrameStyle =
    videoDisplayHeight && cropFrameWidth
      ? `width: ${cropFrameWidth}px; height: ${videoDisplayHeight}px; transform: translateX(${cropFrameX}px);`
      : "";
  $: sourceFrameWidth =
    videoWidth && videoHeight
      ? Math.floor(Math.min(videoWidth, videoHeight * PORTRAIT_RATIO) / 2) * 2
      : 0;
  $: maxSourceCropX = Math.max(0, videoWidth - sourceFrameWidth);
  $: sourceCropX = cropProgressToSourceX(cropProgress);
  $: selectedAnchor = anchors.find((anchor) => anchor.id === selectedAnchorId) || null;
  $: canRemoveSelectedAnchor = Boolean(selectedAnchor && selectedAnchor.type === "manual");
  $: timelineProgress = duration ? clamp(currentTime / duration, 0, 1) : 0;
  $: timelineFillStyle = `width: ${timelineProgress * 100}%;`;

  onMount(() => {
    if (!viewerElement) return;

    const observer = new ResizeObserver(([entry]) => {
      viewerWidth = entry.contentRect.width;
      viewerHeight = entry.contentRect.height;
    });

    observer.observe(viewerElement);

    return () => observer.disconnect();
  });

  function handleFileChange(event) {
    const [file] = event.currentTarget.files;
    if (!file) return;

    if (videoUrl) {
      URL.revokeObjectURL(videoUrl);
    }

    stopPlaybackSync();
    sourceVideoFile = file;
    videoUrl = URL.createObjectURL(file);
    fileName = file.name;
    fileSize = formatBytes(file.size);
    currentTime = 0;
    duration = 0;
    videoWidth = 0;
    videoHeight = 0;
    isPlaying = false;
    cropProgress = 0.5;
    anchors = [];
    selectedAnchorId = null;
    exportProgress = 0;
    exportMessage = "";
  }

  function handleLoadedMetadata() {
    duration = videoElement.duration || 0;
    videoWidth = videoElement.videoWidth || 0;
    videoHeight = videoElement.videoHeight || 0;
    anchors = createRequiredAnchors(duration, cropProgress);
    selectedAnchorId = "anchor-start";
  }

  function handleTimeUpdate() {
    currentTime = videoElement.currentTime || 0;
    applyCropFromAnchors(currentTime);
  }

  function handleTimelinePointerDown(event) {
    if (!videoUrl || isExporting || !duration || !timelineElement) return;
    if (event.button !== undefined && event.button !== 0) return;
    if (event.target.closest(".anchor-marker")) return;

    if (videoElement && !videoElement.paused) {
      videoElement.pause();
    }

    isScrubbingTimeline = true;
    event.currentTarget.setPointerCapture(event.pointerId);
    seekFromTimelinePointer(event);
    event.preventDefault();
  }

  function handleTimelinePointerMove(event) {
    if (!isScrubbingTimeline) return;

    seekFromTimelinePointer(event);
    event.preventDefault();
  }

  function handleTimelinePointerUp(event) {
    if (!isScrubbingTimeline) return;

    isScrubbingTimeline = false;
    event.currentTarget.releasePointerCapture(event.pointerId);
  }

  function handleTimelineKeydown(event) {
    if (!videoUrl || isExporting || !duration) return;

    const smallStep = event.shiftKey ? 1 : 0.1;
    const largeStep = Math.max(duration / 20, 1);
    let nextTime = currentTime;

    if (event.key === "ArrowLeft") nextTime -= smallStep;
    else if (event.key === "ArrowRight") nextTime += smallStep;
    else if (event.key === "PageDown") nextTime -= largeStep;
    else if (event.key === "PageUp") nextTime += largeStep;
    else if (event.key === "Home") nextTime = 0;
    else if (event.key === "End") nextTime = duration;
    else return;

    seekToTime(nextTime);
    event.preventDefault();
  }

  function seekFromTimelinePointer(event) {
    const rect = timelineElement.getBoundingClientRect();
    const pointerProgress = clamp((event.clientX - rect.left) / rect.width, 0, 1);
    seekToTime(pointerProgress * duration);
  }

  function seekToTime(time) {
    const nextTime = clamp(Number(time) || 0, 0, duration || 0);
    currentTime = nextTime;
    applyCropFromAnchors(nextTime);

    if (videoElement) {
      videoElement.currentTime = nextTime;
    }
  }

  async function togglePlayback() {
    if (!videoElement) return;

    if (videoElement.paused) {
      applyCropFromAnchors(videoElement.currentTime || 0);
      await videoElement.play();
    } else {
      videoElement.pause();
    }
  }

  function handleVideoPlay() {
    isPlaying = true;
    startPlaybackSync();
  }

  function handleVideoPause() {
    isPlaying = false;
    stopPlaybackSync();
  }

  function handleVideoEnded() {
    isPlaying = false;
    stopPlaybackSync();
    applyCropFromAnchors(duration);
  }

  function startPlaybackSync() {
    stopPlaybackSync();

    const sync = () => {
      if (!videoElement || videoElement.paused || videoElement.ended) {
        playbackFrameRequest = null;
        return;
      }

      currentTime = videoElement.currentTime || 0;
      applyCropFromAnchors(currentTime);
      playbackFrameRequest = requestAnimationFrame(sync);
    };

    playbackFrameRequest = requestAnimationFrame(sync);
  }

  function stopPlaybackSync() {
    if (playbackFrameRequest) {
      cancelAnimationFrame(playbackFrameRequest);
      playbackFrameRequest = null;
    }
  }

  function handleCropPointerDown(event) {
    if (!videoStageElement || !maxCropX) return;

    if (videoElement && !videoElement.paused) {
      videoElement.pause();
    }

    const frameRect = event.currentTarget.getBoundingClientRect();
    cropDragOffset = event.clientX - frameRect.left;
    isDraggingCrop = true;
    event.currentTarget.setPointerCapture(event.pointerId);
    event.preventDefault();
  }

  function handleCropPointerMove(event) {
    if (!isDraggingCrop || !videoStageElement) return;

    const stageRect = videoStageElement.getBoundingClientRect();
    const nextX = event.clientX - stageRect.left - cropDragOffset;
    setCropFromDisplayX(nextX);
  }

  function handleCropPointerUp(event) {
    isDraggingCrop = false;
    event.currentTarget.releasePointerCapture(event.pointerId);
  }

  function setCropFromDisplayX(nextX) {
    if (!maxCropX) {
      cropProgress = 0.5;
      return;
    }

    cropProgress = clamp(nextX / maxCropX, 0, 1);
    updateSelectedAnchorCrop(cropProgress);
  }

  function addAnchor() {
    if (!videoUrl) return;

    const time = Number(currentTime.toFixed(3));
    const existingIndex = anchors.findIndex((anchor) => Math.abs(anchor.time - time) < ANCHOR_TIME_TOLERANCE);

    if (existingIndex >= 0) {
      const existingAnchor = anchors[existingIndex];
      anchors = anchors.map((anchor, index) =>
        index === existingIndex ? { ...anchor, cropProgress } : anchor,
      );
      selectedAnchorId = existingAnchor.id;
      return;
    }

    const anchorId = crypto.randomUUID();
    anchors = [
      ...anchors,
      {
        id: anchorId,
        type: "manual",
        time,
        cropProgress,
      },
    ].sort((a, b) => a.time - b.time);
    selectedAnchorId = anchorId;
  }

  function selectAnchor(anchor) {
    if (!videoElement) return;

    selectedAnchorId = anchor.id;
    currentTime = anchor.time;
    cropProgress = anchor.cropProgress;
    videoElement.currentTime = anchor.time;
  }

  function removeSelectedAnchor() {
    if (!canRemoveSelectedAnchor) return;

    const removedAnchor = selectedAnchor;
    anchors = anchors.filter((anchor) => anchor.id !== removedAnchor.id);
    const nextAnchor = findNearestAnchor(removedAnchor.time);
    selectedAnchorId = nextAnchor?.id || "anchor-start";

    if (nextAnchor) {
      selectAnchor(nextAnchor);
    }
  }

  function updateSelectedAnchorCrop(nextCropProgress) {
    if (!selectedAnchorId) return;

    anchors = anchors.map((anchor) =>
      anchor.id === selectedAnchorId ? { ...anchor, cropProgress: nextCropProgress } : anchor,
    );
  }

  function findNearestAnchor(time) {
    return anchors.reduce((nearest, anchor) => {
      if (!nearest) return anchor;

      return Math.abs(anchor.time - time) < Math.abs(nearest.time - time) ? anchor : nearest;
    }, null);
  }

  function createRequiredAnchors(videoDuration, progress) {
    const endTime = Number.isFinite(videoDuration) ? videoDuration : 0;

    return [
      {
        id: "anchor-start",
        type: "required",
        label: "Start",
        time: 0,
        cropProgress: progress,
      },
      {
        id: "anchor-end",
        type: "required",
        label: "End",
        time: endTime,
        cropProgress: progress,
      },
    ];
  }

  function applyCropFromAnchors(time) {
    if (isDraggingCrop || anchors.length === 0) return;

    cropProgress = getCropProgressAtTime(time);
  }

  function getCropProgressAtTime(time) {
    const sortedAnchors = [...anchors].sort((a, b) => a.time - b.time);
    const first = sortedAnchors[0];
    const last = sortedAnchors[sortedAnchors.length - 1];

    if (!first || !last) return cropProgress;
    if (time <= first.time) return first.cropProgress;
    if (time >= last.time) return last.cropProgress;

    for (let index = 0; index < sortedAnchors.length - 1; index += 1) {
      const start = sortedAnchors[index];
      const end = sortedAnchors[index + 1];

      if (time >= start.time && time <= end.time) {
        const segmentDuration = end.time - start.time || 1;
        const segmentProgress = (time - start.time) / segmentDuration;
        const easedProgress = easeInOut(segmentProgress);
        return start.cropProgress + (end.cropProgress - start.cropProgress) * easedProgress;
      }
    }

    return last.cropProgress;
  }

  function easeInOut(value) {
    return value < 0.5 ? 2 * value * value : 1 - (-2 * value + 2) ** 2 / 2;
  }

  function cropProgressToSourceX(progress) {
    return Math.round(maxSourceCropX * progress);
  }

  function getAnchorMarkerStyle(anchor) {
    const percentage = duration ? (anchor.time / duration) * 100 : 0;
    const clampedPercentage = clamp(percentage, 0, 100);

    return `left: ${clampedPercentage}%;`;
  }

  async function exportVideo() {
    if (!sourceVideoFile || !videoElement || !videoWidth || !videoHeight || isExporting) return;

    const previousTime = videoElement.currentTime || 0;
    isExporting = true;
    exportProgress = 0;
    exportMessage = "Preparing MP4 export...";
    stopPlaybackSync();

    try {
      videoElement.pause();
      const ffmpeg = await loadFFmpeg();
      const inputName = `input.${getFileExtension(sourceVideoFile.name) || "mp4"}`;
      const outputName = "frametracker.mp4";
      const cropExpression = buildCropXExpression();

      exportMessage = "Loading video into FFmpeg...";
      await ffmpeg.writeFile(inputName, await fetchFile(sourceVideoFile));

      exportMessage = "Encoding MP4...";
      const exitCode = await ffmpeg.exec([
        "-i",
        inputName,
        "-map",
        "0:v:0",
        "-map",
        "0:a?",
        "-vf",
        `crop=w=${sourceFrameWidth}:h=ih:x=${cropExpression}:y=0,scale=${EXPORT_WIDTH}:${EXPORT_HEIGHT},setsar=1`,
        "-c:v",
        "libx264",
        "-preset",
        "veryfast",
        "-crf",
        "21",
        "-pix_fmt",
        "yuv420p",
        "-movflags",
        "+faststart",
        "-c:a",
        "aac",
        "-b:a",
        "160k",
        outputName,
      ]);

      if (exitCode !== 0) {
        throw new Error(`FFmpeg exited with code ${exitCode}`);
      }

      const outputData = await ffmpeg.readFile(outputName);
      downloadBlob(outputData, "video/mp4", outputName);
      await cleanupFFmpegFiles(ffmpeg, [inputName, outputName]);
      exportMessage = "MP4 export complete";
    } catch (error) {
      console.error(error);
      exportMessage = "MP4 export failed";
    } finally {
      isExporting = false;
      exportProgress = 0;
      videoElement.currentTime = previousTime;
      applyCropFromAnchors(previousTime);
    }
  }

  async function loadFFmpeg() {
    if (ffmpegInstance && ffmpegLoaded) {
      return ffmpegInstance;
    }

    exportMessage = "Loading FFmpeg WASM...";
    const [{ FFmpeg }, { fetchFile: fetchFileImport, toBlobURL }] = await Promise.all([
      import("@ffmpeg/ffmpeg"),
      import("@ffmpeg/util"),
    ]);
    fetchFile = fetchFileImport;

    const ffmpeg = new FFmpeg();
    ffmpeg.on("progress", ({ progress }) => {
      exportProgress = clamp(progress || 0, 0, 1);
    });
    ffmpeg.on("log", ({ message }) => {
      if (message.includes("time=")) {
        exportMessage = "Encoding MP4...";
      }
    });
    await ffmpeg.load({
      coreURL: await toBlobURL("/ffmpeg/ffmpeg-core.js", "text/javascript"),
      wasmURL: await toBlobURL("/ffmpeg/ffmpeg-core.wasm", "application/wasm"),
    });

    ffmpegInstance = ffmpeg;
    ffmpegLoaded = true;
    return ffmpeg;
  }

  let fetchFile;

  function buildCropXExpression() {
    const sortedAnchors = [...anchors].sort((a, b) => a.time - b.time);
    if (sortedAnchors.length < 2) {
      return String(sourceCropX);
    }

    let expression = String(cropProgressToSourceX(sortedAnchors[sortedAnchors.length - 1].cropProgress));

    for (let index = sortedAnchors.length - 2; index >= 0; index -= 1) {
      const start = sortedAnchors[index];
      const end = sortedAnchors[index + 1];
      const startX = cropProgressToSourceX(start.cropProgress);
      const endX = cropProgressToSourceX(end.cropProgress);
      const startTime = formatFilterNumber(start.time);
      const endTime = formatFilterNumber(end.time);
      const span = Math.max(end.time - start.time, 0.001);
      const segment = `${startX}+(${endX - startX})*((t-${startTime})/${formatFilterNumber(span)})`;
      expression = `if(lte(t\\,${endTime})\\,${segment}\\,${expression})`;
    }

    return expression;
  }

  function formatFilterNumber(value) {
    return Number(value).toFixed(4);
  }

  function getFileExtension(name) {
    return name.split(".").pop()?.toLowerCase().replace(/[^a-z0-9]/g, "") || "";
  }

  function downloadBlob(data, mimeType, filename) {
    const blob = new Blob([data], { type: mimeType });
    const url = URL.createObjectURL(blob);
    const link = document.createElement("a");
    link.href = url;
    link.download = filename;
    link.click();
    URL.revokeObjectURL(url);
  }

  async function cleanupFFmpegFiles(ffmpeg, paths) {
    await Promise.allSettled(paths.map((path) => ffmpeg.deleteFile(path)));
  }

  function clamp(value, min, max) {
    return Math.min(Math.max(value, min), max);
  }

  function formatTime(totalSeconds) {
    if (!Number.isFinite(totalSeconds)) return "00:00.000";

    const minutes = Math.floor(totalSeconds / 60);
    const seconds = Math.floor(totalSeconds % 60);
    const milliseconds = Math.floor((totalSeconds % 1) * 1000);

    return `${String(minutes).padStart(2, "0")}:${String(seconds).padStart(2, "0")}.${String(
      milliseconds,
    ).padStart(3, "0")}`;
  }

  function formatBytes(bytes) {
    const units = ["B", "KB", "MB", "GB"];
    let value = bytes;
    let unitIndex = 0;

    while (value >= 1024 && unitIndex < units.length - 1) {
      value /= 1024;
      unitIndex += 1;
    }

    return `${value.toFixed(unitIndex === 0 ? 0 : 1)} ${units[unitIndex]}`;
  }
</script>

<svelte:head>
  <title>FrameTracker</title>
</svelte:head>

<main class="app-shell">
  <header
    class="flex items-center justify-between gap-4 rounded-lg border border-app-line bg-app-panel p-3 max-[760px]:grid"
  >
    <div>
      <h1 class="m-0 text-lg leading-tight font-semibold tracking-normal text-app-text">
        FrameTracker
      </h1>
      <p class="mt-1 mb-0 text-[13px] text-app-muted">
        First pass: open a local recording and scrub through it.
      </p>
    </div>

    <label class="file-button">
      <input type="file" accept="video/*" onchange={handleFileChange} />
      Open video
    </label>
  </header>

  <section
    bind:this={viewerElement}
    class="grid min-h-0 place-items-center overflow-hidden rounded-lg border border-app-line bg-[#111416]"
    aria-label="Video viewer"
  >
    {#if videoUrl}
      <div bind:this={videoStageElement} class="relative overflow-hidden bg-black" style={videoStageStyle}>
        <!-- svelte-ignore a11y_media_has_caption - local source footage may not include captions. -->
        <video
          bind:this={videoElement}
          class="block bg-black object-contain"
          style={videoStyle}
          src={videoUrl}
          playsinline
          controls={false}
          onloadedmetadata={handleLoadedMetadata}
          ontimeupdate={handleTimeUpdate}
          onplay={handleVideoPlay}
          onpause={handleVideoPause}
          onended={handleVideoEnded}
        ></video>

        {#if cropFrameWidth}
          <button
            type="button"
            class="crop-frame"
            style={cropFrameStyle}
            aria-label="Vertical crop frame"
            onpointerdown={handleCropPointerDown}
            onpointermove={handleCropPointerMove}
            onpointerup={handleCropPointerUp}
            onpointercancel={handleCropPointerUp}
          ></button>
        {/if}
      </div>
    {:else}
      <div class="grid h-full min-h-80 w-full place-items-center text-[15px] text-app-muted">
        <span>Open a horizontal video to begin.</span>
      </div>
    {/if}
  </section>

  <section
    class="grid gap-2.5 rounded-lg border border-app-line bg-app-panel p-3"
    aria-label="Timeline controls"
  >
    <div
      class="grid grid-cols-[38px_38px_38px_38px_minmax(0,1fr)] items-center gap-2 max-[760px]:grid-cols-[repeat(4,38px)_minmax(0,1fr)]"
    >
      <button
        class="control-button icon-button"
        type="button"
        disabled={!videoUrl || isExporting}
        aria-label={isPlaying ? "Pause" : "Play"}
        title={isPlaying ? "Pause" : "Play"}
        onclick={togglePlayback}
      >
        {#if isPlaying}
          <Pause size={18} strokeWidth={2.2} aria-hidden="true" />
        {:else}
          <Play size={18} strokeWidth={2.2} aria-hidden="true" />
        {/if}
      </button>

      <button
        class="control-button icon-button"
        type="button"
        disabled={!videoUrl || isExporting}
        aria-label="Add anchor"
        title="Add anchor"
        onclick={addAnchor}
      >
        <Plus size={19} strokeWidth={2.2} aria-hidden="true" />
      </button>

      <button
        class="control-button icon-button"
        type="button"
        disabled={!canRemoveSelectedAnchor || isExporting}
        aria-label="Remove selected anchor"
        title="Remove selected anchor"
        onclick={removeSelectedAnchor}
      >
        <Trash2 size={17} strokeWidth={2.2} aria-hidden="true" />
      </button>

      <button
        class="control-button icon-button"
        type="button"
        disabled={!videoUrl || isExporting}
        aria-label={isExporting ? "Exporting MP4" : "Export MP4"}
        title={isExporting ? "Exporting MP4" : "Export MP4"}
        onclick={exportVideo}
      >
        <Download size={18} strokeWidth={2.2} aria-hidden="true" />
      </button>

      <div class="timeline-wrap max-[760px]:col-span-5">
        <div
          bind:this={timelineElement}
          class="timeline-control"
          class:timeline-disabled={!videoUrl || isExporting}
          role="slider"
          tabindex={videoUrl && !isExporting ? 0 : -1}
          aria-label="Video timeline"
          aria-valuemin="0"
          aria-valuemax={duration || 0}
          aria-valuenow={currentTime}
          aria-valuetext={`${formatTime(currentTime)} of ${formatTime(duration)}`}
          onpointerdown={handleTimelinePointerDown}
          onpointermove={handleTimelinePointerMove}
          onpointerup={handleTimelinePointerUp}
          onpointercancel={handleTimelinePointerUp}
          onkeydown={handleTimelineKeydown}
        >
          <div class="timeline-rail" aria-hidden="true">
            <div class="timeline-fill" style={timelineFillStyle}></div>
          </div>

          {#if videoUrl}
          <div class="anchor-track">
            {#each anchors as anchor}
              <button
                type="button"
                class="anchor-marker"
                class:required-anchor={anchor.type === "required"}
                class:selected-anchor={anchor.id === selectedAnchorId}
                style={getAnchorMarkerStyle(anchor)}
                title={anchor.label || "Anchor"}
                onclick={() => selectAnchor(anchor)}
              ></button>
            {/each}
          </div>
          {/if}
        </div>
      </div>
    </div>

    <div
      class="flex items-center justify-between gap-3 text-[13px] text-app-muted tabular-nums max-[760px]:grid"
    >
      <span>{formatTime(currentTime)} / {formatTime(duration)}</span>
      {#if fileName}
        <span>
          {fileName} · {fileSize} · {videoWidth} x {videoHeight} · crop {Math.round(
            cropProgress * 100,
          )}% · source x {sourceCropX}px{#if exportMessage} · {exportMessage}
            {#if isExporting}
              {Math.round(exportProgress * 100)}%
            {/if}
          {/if}
        </span>
      {:else}
        <span>No video loaded</span>
      {/if}
    </div>

  </section>
</main>
