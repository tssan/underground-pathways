<script lang="ts">
	let { tile } = $props();
</script>

{#if tile}
	<div class="wrapper">
		<div>1</div>
		<div>2</div>
		<div>3</div>
		<div>4</div>
		<div>5</div>

		<div>6</div>
		<div>7</div>
		<div>8</div>
		<div>9</div>
		<div>10</div>

		<div>11</div>
		<div>12</div>
		<div>13</div>
		<div>14</div>
		<div>15</div>

		<div>16</div>
		<div>17</div>
		<div>18</div>
		<div>19</div>
		<div>20</div>

		<div>21</div>
		<div>22</div>
		<div>23</div>
		<div>24</div>
		<div>25</div>
	</div>
{:else}
	<div class="wrapper">?</div>
{/if}

<style>
	.wrapper {
		width: 100px;
		height: 100px;
		border: 1px solid black;
		display: grid;
		grid-template-columns: repeat(5, 1fr);
		grid-template-rows: repeat(5, 1fr);
	}
</style>
