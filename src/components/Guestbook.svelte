<script>
import MessageBoard from "./MessageBoard.svelte";

let quote = $state(undefined);

$effect(() => {
	const params = new URLSearchParams(window.location.search);
	const slug = params.get("quote");
	if (slug) {
		quote = {
			slug,
			title: params.get("title") || slug,
			url: `/posts/${slug}/`,
		};
	} else {
		quote = undefined;
	}
});
</script>

<MessageBoard slug="message-board" {quote} />
