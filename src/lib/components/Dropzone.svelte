<script lang="js">
  import { createEventDispatcher } from 'svelte';

  export let accept = '*/*';
  export let minHeight = '360px';
  export let dragText = 'Arraste e solte um arquivo aqui';
  export let subText = 'ou';
  export let buttonText = 'Selecione um arquivo';
  export let removeText = 'Remover arquivo';

  const dispatch = createEventDispatcher();

  let isDragging = false;
  let uploadedFile = null;

  function handleDragOver(event) {
    event.preventDefault();
    isDragging = true;
  }

  function handleDragLeave(event) {
    event.preventDefault();
    isDragging = false;
  }

  function handleDrop(event) {
    event.preventDefault();
    isDragging = false;
    
    const files = event.dataTransfer?.files;
    if (files && files.length > 0) {
      uploadedFile = files[0];
      dispatch('fileSelected', { file: uploadedFile });
    }
  }

  function handleFileInput(event) {
    const target = event.target;
    if (target.files && target.files.length > 0) {
      uploadedFile = target.files[0];
      dispatch('fileSelected', { file: uploadedFile });
    }
  }

  function handleRemoveFile() {
    uploadedFile = null;
    dispatch('fileRemoved');
  }

  function formatFileSize(bytes) {
    if (bytes < 1024) {
      return `${bytes} B`;
    } else if (bytes < 1024 * 1024) {
      return `${(bytes / 1024).toFixed(2)} KB`;
    } else {
      return `${(bytes / (1024 * 1024)).toFixed(2)} MB`;
    }
  }
</script>

<div
  class="dropzone"
  class:dragging={isDragging}
  role="button"
  tabindex="0"
  on:dragover={handleDragOver}
  on:dragleave={handleDragLeave}
  on:drop={handleDrop}
  style="min-height: {minHeight};"
>
  {#if uploadedFile}
    <div class="file-info">
      <p class="file-name">📄 {uploadedFile.name}</p>
      <p class="file-size">{formatFileSize(uploadedFile.size)}</p>
      <button class="remove-file" on:click={handleRemoveFile}>
        {removeText}
      </button>
    </div>
  {:else}
    <div class="dropzone-content">
      <svg class="upload-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor">
        <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"></path>
        <polyline points="17 8 12 3 7 8"></polyline>
        <line x1="12" y1="3" x2="12" y2="15"></line>
      </svg>
      <p class="dropzone-text">{dragText}</p>
      <p class="dropzone-subtext">{subText}</p>
      <label class="upload-button">
        <input
          type="file"
          class="file-input"
          on:change={handleFileInput}
          {accept}
        />
        {buttonText}
      </label>
    </div>
  {/if}
</div>

<style>
  .dropzone {
    width: 100%;
    border: 3px dashed rgba(255, 255, 255, 0.2);
    border-radius: 12px;
    background-color: rgba(255, 255, 255, 0.02);
    display: flex;
    align-items: center;
    justify-content: center;
    transition: all 0.3s ease;
    cursor: pointer;
    box-sizing: border-box;
  }

  .dropzone.dragging {
    border-color: #646cff;
    background-color: rgba(100, 108, 255, 0.1);
  }

  .dropzone-content {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 1rem;
    padding: 2rem;
  }

  .upload-icon {
    width: 64px;
    height: 64px;
    stroke-width: 2;
    color: rgba(255, 255, 255, 0.4);
    margin-bottom: 1rem;
  }

  .dropzone-text {
    font-size: 1.2rem;
    color: rgba(255, 255, 255, 0.7);
    margin: 0;
  }

  .dropzone-subtext {
    font-size: 0.9rem;
    color: rgba(255, 255, 255, 0.5);
    margin: 0;
  }

  .upload-button {
    padding: 0.75rem 1.5rem;
    background-color: #646cff;
    color: white;
    border-radius: 8px;
    cursor: pointer;
    font-weight: 500;
    transition: background-color 0.3s ease;
    margin-top: 0.5rem;
  }

  .upload-button:hover {
    background-color: #535bf2;
  }

  .file-input {
    display: none;
  }

  .file-info {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 1rem;
    padding: 2rem;
  }

  .file-name {
    font-size: 1.2rem;
    color: rgba(255, 255, 255, 0.9);
    margin: 0;
    font-weight: 500;
  }

  .file-size {
    font-size: 0.9rem;
    color: rgba(255, 255, 255, 0.6);
    margin: 0;
  }

  .remove-file {
    padding: 0.5rem 1rem;
    background-color: rgba(255, 255, 255, 0.1);
    color: rgba(255, 255, 255, 0.8);
    border: 1px solid rgba(255, 255, 255, 0.2);
    border-radius: 6px;
    cursor: pointer;
    transition: all 0.3s ease;
  }

  .remove-file:hover {
    background-color: rgba(255, 255, 255, 0.15);
    border-color: rgba(255, 255, 255, 0.3);
  }

  @media (prefers-color-scheme: light) {
    .dropzone {
      border-color: rgba(0, 0, 0, 0.2);
      background-color: rgba(0, 0, 0, 0.02);
    }

    .dropzone.dragging {
      background-color: rgba(100, 108, 255, 0.1);
    }

    .upload-icon {
      color: rgba(0, 0, 0, 0.4);
    }

    .dropzone-text {
      color: rgba(0, 0, 0, 0.7);
    }

    .dropzone-subtext {
      color: rgba(0, 0, 0, 0.5);
    }

    .file-name {
      color: rgba(0, 0, 0, 0.9);
    }

    .file-size {
      color: rgba(0, 0, 0, 0.6);
    }

    .remove-file {
      background-color: rgba(0, 0, 0, 0.05);
      color: rgba(0, 0, 0, 0.8);
      border-color: rgba(0, 0, 0, 0.2);
    }

    .remove-file:hover {
      background-color: rgba(0, 0, 0, 0.1);
      border-color: rgba(0, 0, 0, 0.3);
    }
  }
</style>

