<script lang="js">
  export let value = '';
  export let placeholder = 'Digite seu texto aqui...';
  export let minHeight = '360px';
  export let fontSize = '1.1rem';
  export let padding = '2rem';

  $: {
    // Reactive statements podem ser usados para validações ou transformações
  }
</script>

<textarea
  class="text-input"
  {placeholder}
  bind:value={value}
  style="min-height: {minHeight}; font-size: {fontSize}; padding: {padding};"
></textarea>

<style>
  .text-input {
    width: 100%;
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

  @media (prefers-color-scheme: light) {
    .text-input {
      background-color: rgba(0, 0, 0, 0.05);
      border-color: rgba(0, 0, 0, 0.1);
      color: #213547;
    }

    .text-input::placeholder {
      color: rgba(0, 0, 0, 0.4);
    }
  }
</style>

