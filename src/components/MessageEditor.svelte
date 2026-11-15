<script>
import Icon from "@iconify/svelte";
import { tick } from "svelte";
import EmojiPicker from "./EmojiPicker.svelte";

/** @type {{ parentId?: string, placeholder?: string, autofocus?: boolean, slug?: string, quote?: import("../types/message").Quote, onsuccess?: (data: unknown) => void }} */
let {
	parentId = undefined,
	placeholder = "说点什么吧... (支持 Markdown、表情和 ||隐藏内容||)",
	autofocus = false,
	slug = "message-board",
	quote = undefined,
	onsuccess,
} = $props();

const MAX_CONTENT_LENGTH = 500;

let nickname = $state("");
let qq = $state("");
let email = $state("");
let website = $state("");
let content = $state("");
let submitting = $state(false);
let contentTextarea = $state(undefined);
let activeQuote = $state(undefined);

$effect(() => {
	activeQuote = quote;
});

function clearQuote() {
	activeQuote = undefined;
}

let avatarPreview = $derived(
	qq?.match(/^\d{5,11}$/)
		? `https://q1.qlogo.cn/g?b=qq&nk=${qq}&s=100`
		: `/assets/avatars/default-avatar-1.webp`
);

$effect(() => {
	if (typeof localStorage === "undefined") return;
	localStorage.setItem("message_nickname", nickname);
});
$effect(() => {
	if (typeof localStorage === "undefined" || !qq) return;
	localStorage.setItem("message_qq", qq);
});
$effect(() => {
	if (typeof localStorage === "undefined" || !email) return;
	localStorage.setItem("message_email", email);
});
$effect(() => {
	if (typeof localStorage === "undefined" || !website) return;
	localStorage.setItem("message_website", website);
});

$effect(() => {
	if (typeof localStorage === "undefined") return;

	nickname = localStorage.getItem("message_nickname") || "";
	qq = localStorage.getItem("message_qq") || "";
	email = localStorage.getItem("message_email") || "";
	website = localStorage.getItem("message_website") || "";

	if (autofocus && contentTextarea) {
		contentTextarea.focus();
	}
});

async function handleSubmit() {
	if (!nickname.trim() || !content.trim()) return;
	submitting = true;
	try {
		const res = await fetch("/api/messages/", {
			method: "POST",
			headers: { "Content-Type": "application/json" },
			body: JSON.stringify({
				nickname,
				qq,
				content,
				email,
				website,
				parentId,
				slug,
				quote: activeQuote,
			}),
		});

		const data = await res.json();
		if (res.ok) {
			content = "";
			activeQuote = undefined;
			onsuccess?.(data);
		} else {
			alert(data.error || "发送失败，请重试");
		}
	} catch (e) {
		console.error("Failed to post message", e);
		alert("发送失败，请检查网络连接");
	} finally {
		submitting = false;
	}
}

async function handleEmojiSelect(emoji) {
	if (!emoji || !contentTextarea) return;

	const start = contentTextarea.selectionStart ?? content.length;
	const end = contentTextarea.selectionEnd ?? content.length;
	const before = content.slice(0, start);
	const after = content.slice(end);
	const nextContent = `${before}${emoji}${after}`.slice(0, MAX_CONTENT_LENGTH);
	const nextCursor = Math.min(start + emoji.length, nextContent.length);

	content = nextContent;
	await tick();

	contentTextarea.focus();
	contentTextarea.setSelectionRange(nextCursor, nextCursor);
}
</script>

<div class="flex flex-col gap-4">
	{#if activeQuote?.slug}
		<div class="quote-preview flex items-center gap-3 px-3.5 py-2.5 rounded-lg text-sm">
			<Icon icon="fa6-solid:quote-left" class="text-[var(--primary)] text-base flex-shrink-0" />
			<div class="flex-1 min-w-0 flex flex-col">
				<span class="text-[10px] uppercase tracking-wide opacity-60">引用文章</span>
				<a href={activeQuote.url || `/posts/${activeQuote.slug}/`} target="_blank" rel="noopener noreferrer" class="truncate font-medium hover:underline">{activeQuote.title}</a>
			</div>
			<button onclick={clearQuote} class="shrink-0 w-6 h-6 rounded-md flex items-center justify-center hover:bg-[var(--surface-hover)] transition-colors" aria-label="移除引用">
				<Icon icon="fa6-solid:xmark" class="text-xs" />
			</button>
		</div>
	{/if}
	<div class="flex flex-col sm:flex-row gap-4">
		<div class="relative flex-shrink-0 self-start">
			<div class="w-14 h-14 sm:w-16 sm:h-16 rounded-xl overflow-hidden shadow-sm transition-all duration-500" style="border: 2px solid color-mix(in srgb, var(--primary) 25%, transparent); background: var(--btn-regular-bg);">
				<img 
					src={avatarPreview} 
					alt="Avatar" 
					class="w-full h-full object-cover transition-all duration-500 hover:scale-110"
				/>
			</div>
			<div class="absolute -bottom-1 -right-1 w-4 h-4 rounded-full border-2 bg-[var(--success)]" style="border-color: var(--card-bg);"></div>
		</div>
		<div class="flex-1 flex flex-col gap-3">
			<div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
				<input 
					type="text" 
					bind:value={nickname}
					placeholder="昵称 *"
					class="message-input w-full px-3.5 py-2.5 rounded-lg border-0 outline-none transition-all text-sm text-90"
					maxlength="20"
				/>
				<input 
					type="text" 
					bind:value={qq}
					placeholder="QQ号"
					class="message-input w-full px-3.5 py-2.5 rounded-lg border-0 outline-none transition-all text-sm text-90"
					maxlength="11"
				/>
				<input 
					type="text" 
					bind:value={email}
					placeholder="邮箱"
					class="message-input w-full px-3.5 py-2.5 rounded-lg border-0 outline-none transition-all text-sm text-90"
					maxlength="100"
				/>
				<input 
					type="text" 
					bind:value={website}
					placeholder="个人网站"
					class="message-input w-full px-3.5 py-2.5 rounded-lg border-0 outline-none transition-all text-sm text-90"
					maxlength="100"
				/>
			</div>
			<textarea 
				bind:this={contentTextarea}
				bind:value={content}
				placeholder={placeholder}
				rows="3"
				class="message-input w-full px-3.5 py-2.5 rounded-lg border-0 outline-none transition-all resize-none text-sm text-90 leading-relaxed"
				maxlength={MAX_CONTENT_LENGTH}
			></textarea>
		</div>
	</div>
	
	<div class="flex items-center justify-between gap-3">
		<div class="flex items-center gap-2 min-w-0">
			<EmojiPicker onselect={handleEmojiSelect} />
			<span class="hidden truncate text-[11px] text-30 sm:inline">
				支持 Markdown &middot; 表情 &middot; ||隐藏内容||
			</span>
		</div>
		<button 
			onclick={handleSubmit}
			disabled={submitting || !nickname || !content}
			class="btn-solid shrink-0 px-5 py-2.5 rounded-lg text-sm font-medium"
		>
			{#if submitting}
				<Icon icon="eos-icons:loading" class="text-base" />
				<span>发送中...</span>
			{:else}
				<Icon icon="fa6-solid:paper-plane" class="text-sm" />
				<span>发送</span>
			{/if}
		</button>
	</div>
</div>

<style>
	.quote-preview {
		background: color-mix(in srgb, var(--primary) 8%, transparent);
		box-shadow: inset 3px 0 0 var(--primary);
	}
	.message-input {
		background: color-mix(in srgb, var(--text-primary) 3%, transparent);
		box-shadow: 0 0 0 1px color-mix(in srgb, var(--text-primary) 6%, transparent);
	}
	.message-input:focus {
		background: var(--card-bg);
		box-shadow: 0 0 0 2px var(--primary);
	}
	input::placeholder, textarea::placeholder {
		color: color-mix(in srgb, var(--text-primary) 25%, transparent);
		transition: color 0.2s;
	}
	input:focus::placeholder, textarea:focus::placeholder {
		color: color-mix(in srgb, var(--text-primary) 15%, transparent);
	}
</style>
