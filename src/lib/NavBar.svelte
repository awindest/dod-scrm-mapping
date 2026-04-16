<script lang="ts">
	let searchQuery = $state('')
	let showAuthorsModal = $state(false)

	const authors = [
		{ name: 'Ziad Albermani' },
		{ name: 'Scott Armstrong' },
		{ name: 'Mackenzie Clark' },
		{ name: 'Christian Fernandez' },
		{ name: 'Bill Indest' },
		{ name: 'Sean Kennedy' },
		{ name: 'Executive Leader: David Taylor' }
	]

	function openModal(e: MouseEvent) {
		e.preventDefault()
		showAuthorsModal = true
	}

	function closeModal() {
		showAuthorsModal = false
	}

	function handleBackdropClick(e: MouseEvent) {
		if (e.target === e.currentTarget) closeModal()
	}

	function handleKeydown(e: KeyboardEvent) {
		if (e.key === 'Escape') closeModal()
	}
</script>

<svelte:window onkeydown={handleKeydown} />

<nav class="navbar-glass">
	<div class="navbar-inner">
		<!-- Left: Brand -->
		<a href="https://interos.ai" class="brand">
			<img src="/images/2025-interos-black-logo.png" alt="interos.ai Logo" class="brand-logo" />
			<span class="brand-title">DoD SCRM Attributes Mapping</span>
		</a>

		<!-- Center: Search -->
		<div class="search-wrap">
			<svg
				class="search-icon"
				xmlns="http://www.w3.org/2000/svg"
				viewBox="0 0 20 20"
				fill="currentColor"
				aria-hidden="true"
			>
				<path
					fill-rule="evenodd"
					d="M9 3.5a5.5 5.5 0 1 0 0 11 5.5 5.5 0 0 0 0-11ZM2 9a7 7 0 1 1 12.452 4.391l3.328 3.329a.75.75 0 1 1-1.06 1.06l-3.329-3.328A7 7 0 0 1 2 9Z"
					clip-rule="evenodd"
				/>
			</svg>
			<input
				type="search"
				class="search-input"
				placeholder="Search taxonomy…"
				bind:value={searchQuery}
				aria-label="Search taxonomy"
			/>
		</div>

		<!-- Right: Authors -->
		<div class="nav-right">
			<a href="#authors" class="authors-link" onclick={openModal}>Authors</a>
		</div>
	</div>
</nav>

<!-- Authors Modal -->
{#if showAuthorsModal}
	<!-- svelte-ignore a11y_click_events_have_key_events a11y_no_static_element_interactions -->
	<div class="modal-backdrop">
		<!-- onclick={handleBackdropClick}> -->
		<div class="modal" role="dialog" aria-modal="true" aria-labelledby="modal-title">
			<div class="modal-header">
				<h2 id="modal-title">Authors</h2>
				<button class="modal-close" onclick={closeModal} aria-label="Close">
					<svg
						xmlns="http://www.w3.org/2000/svg"
						viewBox="0 0 20 20"
						fill="currentColor"
						width="20"
						height="20"
					>
						<path
							d="M6.28 5.22a.75.75 0 0 0-1.06 1.06L8.94 10l-3.72 3.72a.75.75 0 1 0 1.06 1.06L10 11.06l3.72 3.72a.75.75 0 1 0 1.06-1.06L11.06 10l3.72-3.72a.75.75 0 0 0-1.06-1.06L10 8.94 6.28 5.22Z"
						/>
					</svg>
				</button>
			</div>
			<div class="modal-body">
				{#each authors as author}
					<div class="author-card">
						<div class="author-info">
							<p class="author-name">{author.name}</p>
						</div>
					</div>
				{/each}
			</div>
		</div>
	</div>
{/if}

<style>
	/* ── Glass Navbar ─────────────────────────────────────────── */
	.navbar-glass {
		position: sticky;
		top: 0;
		z-index: 50;
		width: 100%;
		background: rgba(255, 255, 255, 0.12);
		backdrop-filter: blur(16px) saturate(180%);
		-webkit-backdrop-filter: blur(16px) saturate(180%);
		border-bottom: 1px solid rgba(255, 255, 255, 0.2);
		box-shadow: 0 4px 24px rgba(0, 0, 0, 0.08);
	}

	.navbar-inner {
		display: flex;
		align-items: center;
		max-width: 1400px;
		margin: 0 auto;
		padding: 0.6rem 1.5rem;
		gap: 1rem;
	}

	/* ── Brand ────────────────────────────────────────────────── */
	.brand {
		display: flex;
		align-items: center;
		gap: 0.6rem;
		text-decoration: none;
		flex-shrink: 0;
	}

	.brand-logo {
		height: 2rem;
		width: auto;
	}

	.brand-title {
		font-size: 1rem;
		font-weight: 600;
		color: #1e293b;
		white-space: nowrap;
	}

	/* ── Search ───────────────────────────────────────────────── */
	.search-wrap {
		flex: 1;
		display: flex;
		align-items: center;
		justify-content: center;
		position: relative;
		max-width: 480px;
		margin: 0 auto;
	}

	.search-icon {
		position: absolute;
		left: 0.75rem;
		top: 50%;
		transform: translateY(-50%);
		width: 1rem;
		height: 1rem;
		color: rgba(100, 116, 139, 0.8);
		pointer-events: none;
		z-index: 1;
	}

	.search-input {
		display: block;
		width: 100%;
		padding: 0.45rem 1rem 0.45rem 2.25rem;
		font-size: 0.875rem;
		border-radius: 9999px;
		border: 1px solid rgba(255, 255, 255, 0.35);
		background: rgba(255, 255, 255, 0.25);
		backdrop-filter: blur(8px);
		color: #1e293b;
		outline: none;
		transition:
			background 0.2s,
			border-color 0.2s,
			box-shadow 0.2s;
	}

	.search-input::placeholder {
		color: rgba(100, 116, 139, 0.7);
	}

	.search-input:focus {
		background: rgba(255, 255, 255, 0.45);
		border-color: rgba(99, 102, 241, 0.5);
		box-shadow: 0 0 0 3px rgba(99, 102, 241, 0.15);
	}

	/* ── Right Side ───────────────────────────────────────────── */
	.nav-right {
		display: flex;
		align-items: center;
		flex-shrink: 0;
		margin-left: auto;
	}

	.authors-link {
		font-size: 0.875rem;
		font-weight: 500;
		color: #1e293b;
		text-decoration: none;
		padding: 0.35rem 0.85rem;
		border-radius: 9999px;
		border: 1px solid rgba(30, 41, 59, 0.2);
		background: rgba(255, 255, 255, 0.2);
		transition:
			background 0.2s,
			border-color 0.2s;
	}

	.authors-link:hover {
		background: rgba(255, 255, 255, 0.4);
		border-color: rgba(30, 41, 59, 0.4);
	}

	/* ── Modal ────────────────────────────────────────────────── */
	.modal-backdrop {
		position: fixed;
		inset: 0;
		z-index: 100;
		display: flex;
		align-items: center;
		justify-content: center;
		background: rgba(15, 23, 42, 0.4);
		backdrop-filter: blur(4px);
		-webkit-backdrop-filter: blur(4px);
	}

	.modal {
		background: rgba(255, 255, 255, 0.85);
		backdrop-filter: blur(24px) saturate(200%);
		-webkit-backdrop-filter: blur(24px) saturate(200%);
		border: 1px solid rgba(255, 255, 255, 0.5);
		border-radius: 1rem;
		box-shadow: 0 20px 60px rgba(0, 0, 0, 0.2);
		width: 90%;
		max-width: 480px;
		overflow: hidden;
	}

	.modal-header {
		display: flex;
		align-items: center;
		justify-content: space-between;
		padding: 1.25rem 1.5rem 1rem;
		border-bottom: 1px solid rgba(0, 0, 0, 0.08);
	}

	.modal-header h2 {
		font-size: 1.125rem;
		font-weight: 600;
		color: #1e293b;
		margin: 0;
	}

	.modal-close {
		display: flex;
		align-items: center;
		justify-content: center;
		width: 2rem;
		height: 2rem;
		border-radius: 0.5rem;
		border: none;
		background: transparent;
		color: #64748b;
		cursor: pointer;
		transition:
			background 0.15s,
			color 0.15s;
	}

	.modal-close:hover {
		background: rgba(0, 0, 0, 0.06);
		color: #1e293b;
	}

	.modal-body {
		padding: 1rem 1.5rem 1.5rem;
		display: flex;
		flex-direction: column;
		gap: 1rem;
	}

	.author-card {
		display: flex;
		align-items: center;
		gap: 1rem;
		padding: 0.75rem;
		border-radius: 0.75rem;
		background: rgba(255, 255, 255, 0.6);
		border: 1px solid rgba(0, 0, 0, 0.06);
	}

	.author-info {
		display: flex;
		flex-direction: column;
		gap: 0.15rem;
	}

	.author-name {
		margin: 0;
		font-weight: 600;
		font-size: 0.9rem;
		color: #1e293b;
	}
</style>
