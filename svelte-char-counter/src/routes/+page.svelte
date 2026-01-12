<script lang="ts">
  let text = '';
  const maxChars = 280;
  let showWords = true;

  // Derived values (auto-updates when `text` changes)
  $: charCount = text.length;

  // Count "real" words (handles extra spaces/newlines)
  $: wordCount =
    text.trim().length === 0 ? 0 : text.trim().split(/\s+/).length;

  $: remaining = maxChars - charCount;

  $: isOver = remaining < 0;
  $: isNear = remaining <= 20 && remaining >= 0;

  function clearText() {
    text = '';
  }

  function fillExample() {
    text =
      'Write something here…\n\nThis is a quick Svelte project that shows live counts, a limit warning, and clean UI.';
  }
</script>

<main class="wrap">
  <section class="card">
    <header class="header">
      <div>
        <h1>Live Character Counter</h1>
        <p class="sub">Type below — counts update instantly.</p>
      </div>

      <label class="toggle">
        <input type="checkbox" bind:checked={showWords} />
        <span>Show words</span>
      </label>
    </header>

    <div class="field">
      <label class="label" for="text">Your text</label>
      <textarea
        id="text"
        bind:value={text}
        placeholder="Start typing..."
        rows="8"
        class:isOver={isOver}
      />
    </div>

    <div class="stats">
      <div class="stat">
        <span class="statLabel">Characters</span>
        <span class="statValue">{charCount}</span>
      </div>

      {#if showWords}
        <div class="stat">
          <span class="statLabel">Words</span>
          <span class="statValue">{wordCount}</span>
        </div>
      {/if}

      <div class="stat right">
        <span class="statLabel">Remaining</span>
        <span class:isNear={isNear} class:isOver={isOver} class="statValue">
          {remaining}
        </span>
      </div>
    </div>

    <div class="actions">
      <button class="btn ghost" type="button" on:click={fillExample}>
        Fill example
      </button>
      <button class="btn" type="button" on:click={clearText} disabled={text.length === 0}>
        Clear
      </button>
    </div>

    {#if isOver}
      <p class="warning">
        You’re <strong>{Math.abs(remaining)}</strong> characters over the limit.
      </p>
    {:else if isNear}
      <p class="hint">Getting close — you have {remaining} characters left.</p>
    {/if}
  </section>
</main>

<style>
  :global(body) {
    margin: 0;
    font-family: system-ui, -apple-system, Segoe UI, Roboto, Helvetica, Arial, sans-serif;
    background: radial-gradient(1200px 600px at 20% 10%, #1b2a4a 0%, transparent 60%),
      radial-gradient(900px 500px at 90% 20%, #3a1b4a 0%, transparent 55%),
      #0b1020;
    color: #e9ecf1;
  }

  .wrap {
    min-height: 100vh;
    display: grid;
    place-items: center;
    padding: 24px;
  }

  .card {
    width: min(720px, 100%);
    background: rgba(255, 255, 255, 0.06);
    border: 1px solid rgba(255, 255, 255, 0.12);
    border-radius: 18px;
    padding: 22px;
    box-shadow: 0 20px 60px rgba(0, 0, 0, 0.45);
    backdrop-filter: blur(10px);
  }

  .header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 16px;
    margin-bottom: 16px;
  }

  h1 {
    font-size: 22px;
    margin: 0;
    letter-spacing: 0.2px;
  }

  .sub {
    margin: 6px 0 0;
    color: rgba(233, 236, 241, 0.72);
    font-size: 14px;
  }

  .toggle {
    display: inline-flex;
    align-items: center;
    gap: 10px;
    font-size: 14px;
    color: rgba(233, 236, 241, 0.8);
    user-select: none;
  }

  .toggle input {
    width: 16px;
    height: 16px;
    accent-color: #8b5cf6;
  }

  .field {
    display: grid;
    gap: 8px;
    margin-top: 10px;
  }

  .label {
    font-size: 13px;
    color: rgba(233, 236, 241, 0.85);
  }

  textarea {
    width: 100%;
    resize: vertical;
    border-radius: 14px;
    padding: 14px 14px;
    border: 1px solid rgba(255, 255, 255, 0.14);
    background: rgba(0, 0, 0, 0.22);
    color: #e9ecf1;
    outline: none;
    line-height: 1.5;
    font-size: 15px;
    transition: border-color 150ms ease, box-shadow 150ms ease;
  }

  textarea:focus {
    border-color: rgba(139, 92, 246, 0.75);
    box-shadow: 0 0 0 4px rgba(139, 92, 246, 0.18);
  }

  textarea.isOver {
    border-color: rgba(239, 68, 68, 0.85);
    box-shadow: 0 0 0 4px rgba(239, 68, 68, 0.18);
  }

  .stats {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 12px;
    margin-top: 14px;
  }

  .stat {
    border-radius: 14px;
    border: 1px solid rgba(255, 255, 255, 0.12);
    background: rgba(255, 255, 255, 0.05);
    padding: 12px;
    display: grid;
    gap: 4px;
  }

  .stat.right {
    text-align: right;
  }

  .statLabel {
    font-size: 12px;
    color: rgba(233, 236, 241, 0.7);
  }

  .statValue {
    font-size: 18px;
    font-weight: 700;
    letter-spacing: 0.2px;
  }

  .statValue.isNear {
    color: #fbbf24;
  }

  .statValue.isOver {
    color: #ef4444;
  }

  .actions {
    display: flex;
    gap: 10px;
    justify-content: flex-end;
    margin-top: 14px;
  }

  .btn {
    border: 1px solid rgba(255, 255, 255, 0.14);
    background: rgba(255, 255, 255, 0.10);
    color: #e9ecf1;
    padding: 10px 12px;
    border-radius: 12px;
    cursor: pointer;
    font-weight: 600;
    transition: transform 120ms ease, background 120ms ease, border-color 120ms ease;
  }

  .btn:hover {
    transform: translateY(-1px);
    background: rgba(255, 255, 255, 0.14);
    border-color: rgba(255, 255, 255, 0.20);
  }

  .btn:disabled {
    opacity: 0.5;
    cursor: not-allowed;
    transform: none;
  }

  .btn.ghost {
    background: transparent;
  }

  .warning,
  .hint {
    margin: 14px 2px 0;
    font-size: 14px;
    color: rgba(233, 236, 241, 0.85);
  }

  .warning strong {
    color: #ef4444;
  }
</style>
