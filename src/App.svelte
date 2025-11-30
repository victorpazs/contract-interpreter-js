<script lang="js">
  let activeTab= 'digitar';
  let textContent = '';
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
    }
  }

  function handleFileInput(event) {
    const target = event.target;
    if (target.files && target.files.length > 0) {
      uploadedFile = target.files[0];
    }
  }
</script>

<div class="container">
  <h1 class="hero-text">Central de contatos</h1>

  <div class="tabs-container">
    <button
      class="tab"
      class:active={activeTab === 'digitar'}
      on:click={() => activeTab = 'digitar'}
    >
      Digitar
    </button>
    <button
      class="tab"
      class:active={activeTab === 'upload'}
      on:click={() => activeTab = 'upload'}
    >
      Fazer upload
    </button>
  </div>

  <div class="content-area">
    {#if activeTab === 'digitar'}
      <textarea
        class="text-input"
        placeholder="Digite seu texto aqui..."
        bind:value={textContent}
      ></textarea>
    {:else}
      <div
        class="dropzone"
        class:dragging={isDragging}
        role="button"
        tabindex="0"
        on:dragover={handleDragOver}
        on:dragleave={handleDragLeave}
        on:drop={handleDrop}
      >
        {#if uploadedFile}
          <div class="file-info">
            <p class="file-name">📄 {uploadedFile.name}</p>
            <p class="file-size">{(uploadedFile.size / 1024).toFixed(2)} KB</p>
            <button class="remove-file" on:click={() => uploadedFile = null}>
              Remover arquivo
            </button>
          </div>
        {:else}
          <div class="dropzone-content">
            <svg class="upload-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor">
              <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"></path>
              <polyline points="17 8 12 3 7 8"></polyline>
              <line x1="12" y1="3" x2="12" y2="15"></line>
            </svg>
            <p class="dropzone-text">Arraste e solte um arquivo aqui</p>
            <p class="dropzone-subtext">ou</p>
            <label class="upload-button">
              <input
                type="file"
                class="file-input"
                on:change={handleFileInput}
                accept="*/*"
              />
              Selecione um arquivo
            </label>
          </div>
        {/if}
      </div>
    {/if}
  </div>
</div>
 
<style>
  .container {
    max-width: 1600px;
    margin: 0 auto;
    padding: 2rem;
    width: 100%;
  }

  .hero-text {
    font-size: 3.5rem;
    font-weight: 700;
    text-align: center;
    margin-bottom: 3rem;
    color: white;
  }

  .tabs-container {
    display: flex;
    justify-content: center;
    gap: 1rem;
    margin-bottom: 2rem;
    padding-bottom: 0.5rem;
  }

  .tab {
    padding: 0.75rem 2rem;
    font-size: 1.1rem;
    font-weight: 500;
    background: transparent;
    border: none;
    border-bottom: 3px solid transparent;
    color: rgba(255, 255, 255, 0.6);
    cursor: pointer;
    transition: all 0.3s ease;
    position: relative;
    top: 2px;
  }

  .tab:hover {
    color: rgba(255, 255, 255, 0.9);
  }

  .tab.active {
    color: #646cff;
    border-bottom-color: #646cff;
  }

  .content-area {
    min-height: 360px;
    width: 100%;
    border-radius: 12px;
    overflow: hidden;
  }

  .text-input {
    width: 100%;
    min-height: 360px;
    padding: 2rem;
    font-size: 1.1rem;
    font-family: inherit;
    background-color: rgba(255, 255, 255, 0.05);
    border: 3px solid rgba(255, 255, 255, 0.1);
    border-radius: 12px;
    color: rgba(255, 255, 255, 0.87);
    resize: vertical;
    transition: border-color 0.3s ease;
    box-sizing: border-box;
  }

  .text-input:focus {
    outline: none;
    border-color: #646cff;
  }

  .text-input::placeholder {
    color: rgba(255, 255, 255, 0.4);
  }

  .dropzone {
    width: 100%;
    min-height: 360px;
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
    .hero-text {
      background: linear-gradient(135deg, #646cff 0%, #535bf2 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      background-clip: text;
    }

    .tab {
      color: rgba(0, 0, 0, 0.6);
    }

    .tab:hover {
      color: rgba(0, 0, 0, 0.9);
    }

    .text-input {
      background-color: rgba(0, 0, 0, 0.05);
      border-color: rgba(0, 0, 0, 0.1);
      color: #213547;
    }

    .text-input::placeholder {
      color: rgba(0, 0, 0, 0.4);
    }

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
