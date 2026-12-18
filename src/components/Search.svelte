<script lang="ts">
import { url } from "@utils/url-utils.ts";

// 防抖函数
function debounce<T extends (...args: unknown[]) => unknown>(
	func: T,
	wait: number,
): (...args: Parameters<T>) => void {
	let timeout: NodeJS.Timeout;
	return (...args: Parameters<T>) => {
		clearTimeout(timeout);
		timeout = setTimeout(() => func(...args), wait);
	};
}

interface SearchResult {
	url: string;
	meta: {
		title: string;
	};
	excerpt: string;
	urlPath?: string;
}

interface RssPost {
	title: string;
	description: string;
	content: string;
	link: string;
	fullLink: string;
}

let keywordDesktop = "";
let keywordMobile = "";
let result: SearchResult[] = [];
let isSearching = false;
let posts: RssPost[] = [];
let rssLoaded = false; // 标记 RSS 是否已加载

// 按需加载 RSS 数据
const loadRSS = async (): Promise<void> => {
	if (rssLoaded) return; // 如果已经加载过，直接返回

	try {
		const response = await fetch("/rss.xml");
		const text = await response.text();
		const parser = new DOMParser();
		const xml = parser.parseFromString(text, "text/xml");
		const items = xml.querySelectorAll("item");

		posts = Array.from(items).map((item) => {
			// 尝试多种方式获取content:encoded内容
			let content = "";
			const contentEncoded =
				item.getElementsByTagNameNS("*", "encoded")[0]?.textContent ||
				item.querySelector("*|encoded")?.textContent ||
				"";

			if (contentEncoded) {
				// 移除HTML标签并解码HTML实体
				const tempDiv = document.createElement("div");
				tempDiv.innerHTML = contentEncoded;
				content = tempDiv.textContent || tempDiv.innerText || "";
			}

			// 从link中提取相对路径
			const linkText = item.querySelector("link")?.textContent || "";
			let relativePath = "";

			// 处理多种可能的URL格式
			if (linkText.includes("/posts/")) {
				// 匹配 /posts/ 后的所有内容（包括多级路径）
				const match = linkText.match(/\/posts\/(.+?)(?:\/$|$)/);
				if (match) {
					relativePath = match[1];
				}
			} else {
				// 如果不包含 /posts/，尝试获取最后的路径部分
				const urlParts = linkText.split("/").filter(Boolean);
				relativePath = urlParts[urlParts.length - 1] || "";
			}

			return {
				title: item.querySelector("title")?.textContent || "",
				description: item.querySelector("description")?.textContent || "",
				content: content,
				link: relativePath,
				fullLink: linkText, // 保留完整链接以备用
			};
		});

		rssLoaded = true; // 标记为已加载
	} catch (error) {
		console.error("Error fetching RSS:", error);
	}
};

const togglePanel = () => {
	const panel = document.getElementById("search-panel");
	panel?.classList.toggle("float-panel-closed");
};

const setPanelVisibility = (show: boolean, isDesktop: boolean): void => {
	const panel = document.getElementById("search-panel");
	if (!panel || !isDesktop) return;

	if (show) {
		panel.classList.remove("float-panel-closed");
	} else {
		panel.classList.add("float-panel-closed");
	}
};

const highlightText = (text: string, keyword: string): string => {
	if (!keyword) return text;
	const escapedKeyword = keyword.replace(/[.*+?^${}()|[\]\\]/g, "\\$&");
	const regex = new RegExp(`(${escapedKeyword})`, "gi");
	return text.replace(regex, "<mark>$1</mark>");
};

// 优化的搜索函数，提升性能
const search = async (keyword: string, isDesktop: boolean): Promise<void> => {
	if (!keyword.trim()) {
		setPanelVisibility(false, isDesktop);
		result = [];
		return;
	}

	// 在搜索前确保 RSS 数据已加载
	await loadRSS();

	isSearching = true;

	try {
		const keywordLower = keyword.toLowerCase().trim();
		const searchResults = posts
			.filter((post) => {
				// 优化搜索逻辑，减少字符串操作
				const titleMatch = post.title.toLowerCase().includes(keywordLower);
				const descMatch = post.description
					?.toLowerCase()
					.includes(keywordLower);
				const linkMatch = post.link.toLowerCase().includes(keywordLower);
				const contentMatch = post.content.toLowerCase().includes(keywordLower);

				return titleMatch || descMatch || linkMatch || contentMatch;
			})
			.map((post) => {
				const contentLower = post.content.toLowerCase();
				const contentIndex = contentLower.indexOf(keywordLower);

				let excerpt = "";
				if (contentIndex !== -1) {
					const start = Math.max(0, contentIndex - 50);
					const end = Math.min(post.content.length, contentIndex + 100);
					excerpt = post.content.substring(start, end);
					if (start > 0) excerpt = `...${excerpt}`;
					if (end < post.content.length) excerpt = `${excerpt}...`;
				} else {
					excerpt = post.description || `${post.content.substring(0, 150)}...`;
				}

				const postUrl = post.link.startsWith("/")
					? post.link
					: `/posts/${post.link}/`;

				return {
					url: url(postUrl),
					meta: {
						title: post.title,
					},
					excerpt: highlightText(excerpt, keyword),
					urlPath: postUrl,
				};
			});

		result = searchResults;
		setPanelVisibility(result.length > 0, isDesktop);
	} catch (error) {
		console.error("Search error:", error);
		result = [];
		setPanelVisibility(false, isDesktop);
	} finally {
		isSearching = false;
	}
};

// 创建防抖搜索函数
const debouncedSearch = debounce(search, 300);

// 不再在组件挂载时自动加载 RSS，改为按需加载
// onMount(async () => {
// 	// RSS 现在会在首次搜索时按需加载
// });

$: if (keywordDesktop !== undefined) {
	debouncedSearch(keywordDesktop, true);
}

$: if (keywordMobile !== undefined) {
	debouncedSearch(keywordMobile, false);
}
</script>

<!-- search bar for desktop view -->
<div id="search-bar" class="hidden lg:flex transition-all items-center h-11 mr-2 rounded-lg
      bg-black/[0.04] hover:bg-black/[0.06] focus-within:bg-black/[0.06]
      dark:bg-white/5 dark:hover:bg-white/10 dark:focus-within:bg-white/10
">
    <svg aria-hidden="true" class="w-5 h-5 absolute pointer-events-none ml-3 transition my-auto text-black/40 dark:text-white/40" viewBox="0 0 24 24" fill="currentColor"><path d="m19.6 21l-6.3-6.3q-.75.6-1.725.95T9.5 16q-2.725 0-4.612-1.888T3 9.5t1.888-4.612T9.5 3t4.613 1.888T16 9.5q0 1.1-.35 2.075T14.7 13.3l6.3 6.3zM9.5 14q1.875 0 3.188-1.312T14 9.5t-1.312-3.187T9.5 5T6.313 6.313T5 9.5t1.313 3.188T9.5 14"/></svg>
    <input placeholder="搜索文章..." aria-label="搜索文章" bind:value={keywordDesktop} on:focus={() => debouncedSearch(keywordDesktop, true)}
           class="transition-all pl-10 text-sm bg-transparent outline-0
         h-full w-40 active:w-60 focus:w-60 text-black/70 dark:text-white/75 placeholder:text-black/45 dark:placeholder:text-white/45"
    >
</div>

<!-- toggle btn for phone/tablet view -->
<button on:click={togglePanel} aria-label="打开搜索" id="search-switch"
        class="btn-plain scale-animation lg:!hidden rounded-lg w-11 h-11 active:scale-90">
    <svg aria-hidden="true" class="w-5 h-5" viewBox="0 0 24 24" fill="currentColor"><path d="m19.6 21l-6.3-6.3q-.75.6-1.725.95T9.5 16q-2.725 0-4.612-1.888T3 9.5t1.888-4.612T9.5 3t4.613 1.888T16 9.5q0 1.1-.35 2.075T14.7 13.3l6.3 6.3zM9.5 14q1.875 0 3.188-1.312T14 9.5t-1.312-3.187T9.5 5T6.313 6.313T5 9.5t1.313 3.188T9.5 14"/></svg>
</button>

<!-- search panel -->
<div id="search-panel" class="float-panel float-panel-closed search-panel absolute md:w-[30rem]
top-20 left-4 md:left-[unset] right-4 shadow-2xl rounded-2xl p-2">

    <!-- search bar inside panel for phone/tablet -->
    <div id="search-bar-inside" class="flex relative lg:hidden transition-all items-center h-11 rounded-xl
      bg-black/[0.04] hover:bg-black/[0.06] focus-within:bg-black/[0.06]
      dark:bg-white/5 dark:hover:bg-white/10 dark:focus-within:bg-white/10
  ">
        <svg aria-hidden="true" class="w-5 h-5 absolute pointer-events-none ml-3 transition my-auto text-black/40 dark:text-white/40" viewBox="0 0 24 24" fill="currentColor"><path d="m19.6 21l-6.3-6.3q-.75.6-1.725.95T9.5 16q-2.725 0-4.612-1.888T3 9.5t1.888-4.612T9.5 3t4.613 1.888T16 9.5q0 1.1-.35 2.075T14.7 13.3l6.3 6.3zM9.5 14q1.875 0 3.188-1.312T14 9.5t-1.312-3.187T9.5 5T6.313 6.313T5 9.5t1.313 3.188T9.5 14"/></svg>
        <input placeholder="搜索文章..." aria-label="搜索文章" bind:value={keywordMobile}
               class="pl-10 absolute inset-0 text-sm bg-transparent outline-0
               focus:w-60 text-black/70 dark:text-white/75"
        >
    </div>

    <!-- search results -->
    {#each result as item}
        <a href={item.url}
           class="transition first-of-type:mt-2 lg:first-of-type:mt-0 group block
       rounded-xl text-lg px-3 py-2 hover:bg-[var(--btn-plain-bg-hover)] active:bg-[var(--btn-plain-bg-active)]">
            <div class="transition text-90 inline-flex items-center font-bold group-hover:text-[var(--primary)]">
                {item.meta.title}<svg aria-hidden="true" class="w-3.5 h-3.5 transition translate-x-1 my-auto text-[var(--primary)]" viewBox="0 0 24 24" fill="currentColor"><path d="M12.6 12L8.7 8.1q-.275-.275-.275-.7t.275-.7t.7-.275t.7.275l4.6 4.6q.15.15.213.325t.062.375t-.062.375t-.213.325l-4.6 4.6q-.275.275-.7.275t-.7-.275t-.275-.7t.275-.7z"/></svg>
            </div>
            <div class="transition text-xs mb-1 font-mono text-black/40 dark:text-white/40
                        group-hover:text-black/60 dark:group-hover:text-white/60">
                {item.urlPath}
            </div>
            <div class="transition text-sm text-50">
                {@html item.excerpt}
            </div>
        </a>
    {/each}
</div>

<style>
  input:focus {
    outline: 0;
  }
  .search-panel {
    max-height: calc(100vh - 100px);
    overflow-y: auto;
  }
</style>