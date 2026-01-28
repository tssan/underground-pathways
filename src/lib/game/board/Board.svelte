<script lang="ts">
	import BoardTile from '$lib/game/board/BoardTile.svelte';

	let tileSample = { id: 1 };
</script>

<div class="wrapper">
	<!-- 1 -->
	<BoardTile />
	<BoardTile />
	<BoardTile />
	<BoardTile />
	<BoardTile />
	<BoardTile />
	<BoardTile />
	<BoardTile />
	<BoardTile />
	<!-- 2 -->
	<BoardTile />
	<BoardTile />
	<BoardTile />
	<BoardTile />
	<BoardTile />
	<BoardTile />
	<BoardTile />
	<BoardTile />
	<BoardTile />
	<!-- 3 -->
	<BoardTile />
	<BoardTile />
	<BoardTile />
	<BoardTile />
	<BoardTile />
	<BoardTile />
	<BoardTile />
	<BoardTile />
	<BoardTile />
	<!-- 4 -->
	<BoardTile />
	<BoardTile />
	<BoardTile />
	<BoardTile />
	<BoardTile />
	<BoardTile />
	<BoardTile />
	<BoardTile />
	<BoardTile />
	<!-- 5 -->
	<BoardTile />
	<BoardTile />
	<BoardTile />
	<BoardTile />
	<BoardTile tile={tileSample} />
	<BoardTile />
	<BoardTile />
	<BoardTile />
	<BoardTile />
	<!-- 6 -->
	<BoardTile />
	<BoardTile />
	<BoardTile />
	<BoardTile />
	<BoardTile />
	<BoardTile />
	<BoardTile />
	<BoardTile />
	<BoardTile />
	<!-- 7 -->
	<BoardTile />
	<BoardTile />
	<BoardTile />
	<BoardTile />
	<BoardTile />
	<BoardTile />
	<BoardTile />
	<BoardTile />
	<BoardTile />
	<!-- 8 -->
	<BoardTile />
	<BoardTile />
	<BoardTile />
	<BoardTile />
	<BoardTile />
	<BoardTile />
	<BoardTile />
	<BoardTile />
	<BoardTile />
	<!-- 9 -->
	<BoardTile />
	<BoardTile />
	<BoardTile />
	<BoardTile />
	<BoardTile />
	<BoardTile />
	<BoardTile />
	<BoardTile />
	<BoardTile />
</div>

<style>
	.wrapper {
		display: grid;
		grid-template-columns: repeat(9, 1fr);
		grid-template-rows: repeat(9, 1fr);
		width: 1010px;
		height: 1010px;
	}
</style>
