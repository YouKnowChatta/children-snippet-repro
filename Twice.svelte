<ul>
	{#snippet children()}
		<li>Hello</li>
	{/snippet}
	{@render children()}
	{@render children()}
</ul>

<ul>
	{#snippet item()}
		<li>Hello</li>
	{/snippet}
	{@render item()}
	{@render item()}
</ul>
