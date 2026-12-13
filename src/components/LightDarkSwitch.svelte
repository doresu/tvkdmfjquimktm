<script lang="ts">
import { AUTO_MODE, DARK_MODE, LIGHT_MODE } from "@constants/constants.ts";
import {
	applyThemeToDocument,
	getStoredTheme,
	setTheme,
} from "@utils/setting-utils.ts";
import { onMount } from "svelte";
import type { LIGHT_DARK_MODE } from "@/types/config.ts";

const seq: LIGHT_DARK_MODE[] = [LIGHT_MODE, DARK_MODE, AUTO_MODE];
let mode: LIGHT_DARK_MODE = $state(AUTO_MODE);

// 存储媒体查询监听器，避免重复创建
let darkModePreference: MediaQueryList;
let changeThemeWhenSchemeChanged: (e: MediaQueryListEvent) => void;

onMount(() => {
	mode = getStoredTheme();

	// 监听系统主题变化（当处于AUTO_MODE时）
	darkModePreference = window.matchMedia("(prefers-color-scheme: dark)");
	changeThemeWhenSchemeChanged = (_e) => {
		// 只有在自动模式下才响应系统主题变化
		if (mode === AUTO_MODE) {
			applyThemeToDocument(AUTO_MODE);
		}
	};
	darkModePreference.addEventListener("change", changeThemeWhenSchemeChanged);

	// 清理函数
	return () => {
		darkModePreference.removeEventListener(
			"change",
			changeThemeWhenSchemeChanged,
		);
	};
});

function switchScheme(newMode: LIGHT_DARK_MODE) {
	mode = newMode;
	setTheme(newMode);

	// 如果切换到自动模式，立即应用系统主题
	if (newMode === AUTO_MODE) {
		applyThemeToDocument(AUTO_MODE);
	}
}

function toggleScheme() {
	let i = 0;
	for (; i < seq.length; i++) {
		if (seq[i] === mode) {
			break;
		}
	}
	switchScheme(seq[(i + 1) % seq.length]);
}

// 使用防抖函数优化面板显示/隐藏
let panelTimeout: number | null = null;

function showPanel() {
	if (panelTimeout) {
		clearTimeout(panelTimeout);
		panelTimeout = null;
	}

	const panel = document.querySelector(
		"#light-dark-panel",
	) as HTMLElement | null;
	if (panel) {
		panel.classList.remove("float-panel-closed");
	}
}

function hidePanel() {
	// 添加防抖延迟，避免鼠标快速移动时的闪烁
	if (panelTimeout) {
		clearTimeout(panelTimeout);
	}

	panelTimeout = window.setTimeout(() => {
		const panel = document.querySelector(
			"#light-dark-panel",
		) as HTMLElement | null;
		if (panel) {
			panel.classList.add("float-panel-closed");
		}
		panelTimeout = null;
	}, 150);
}
</script>

<!-- z-50 make the panel higher than other float panels -->
<div class="relative z-50" onmouseleave={hidePanel}>
    <button aria-label="Light/Dark Mode" aria-haspopup="menu" class="relative btn-plain scale-animation rounded-lg h-11 w-11 active:scale-90" id="scheme-switch" onclick={toggleScheme} onmouseenter={showPanel}>
        <div class="absolute flex items-center justify-center" class:opacity-0={mode !== LIGHT_MODE}>
            <svg aria-hidden="true" class="w-5 h-5" viewBox="0 0 24 24" fill="currentColor"><path d="M12 15q1.25 0 2.125-.875T15 12t-.875-2.125T12 9t-2.125.875T9 12t.875 2.125T12 15m0 2q-2.075 0-3.537-1.463T7 12t1.463-3.537T12 7t3.538 1.463T17 12t-1.463 3.538T12 17m-7-4H1q-.425 0-.712-.288T0 12t.288-.712T1 11h4q.425 0 .713.288T6 12t-.288.713T5 13m18 0h-4q-.425 0-.712-.288T18 12t.288-.712T19 11h4q.425 0 .713.288T24 12t-.288.713T23 13M12 6q-.425 0-.712-.288T11 5V1q0-.425.288-.712T12 0t.713.288T13 1v4q0 .425-.288.713T12 6m0 18q-.425 0-.712-.288T11 23v-4q0-.425.288-.712T12 18t.713.288T13 19v4q0 .425-.288.713T12 24M6.35 7.75L4.225 5.65q-.275-.3-.262-.712t.287-.713q.3-.275.713-.275t.712.275L7.75 6.35q.275.3.275.7t-.275.7q-.275.275-.7.275t-.7-.275m11.975 11.975L16.25 17.65q-.275-.275-.275-.687t.275-.713q.275-.275.688-.275t.712.275l2.125 2.1q.275.3.263.713t-.288.712q-.3.275-.712.275t-.713-.275m-2.075-12q-.275-.275-.275-.7t.275-.7l2.1-2.125q.3-.275.713-.262t.712.287q.275.3.275.713t-.275.712L17.65 7.75q-.3.275-.7.275t-.7-.275M4.225 19.775q-.275-.3-.275-.712t.275-.713l2.125-2.1q.275-.275.688-.275t.712.275q.275.275.275.688t-.275.712l-2.1 2.125q-.3.275-.712.263t-.713-.288"/></svg>
        </div>
        <div class="absolute flex items-center justify-center" class:opacity-0={mode !== DARK_MODE}>
            <svg aria-hidden="true" class="w-5 h-5" viewBox="0 0 24 24" fill="currentColor"><path d="M12.058 20q-3.334 0-5.667-2.333T4.058 12q0-2.97 1.992-5.172t4.85-2.67q.36-.058.65.174q.29.231.26.605q-.136 1.547.416 3.047q.552 1.5 1.716 2.665t2.665 1.716t3.047.416q.374-.03.605.26q.232.29.174.65q-.468 2.858-2.67 4.85T12.058 20m0-2q2.2 0 3.95-1.212t2.55-3.163q-1.25-.15-2.4-.637t-2.1-1.438t-1.437-2.1t-.638-2.4q-1.95.8-3.162 2.55T6.058 12q0 2.5 1.75 4.25T12.058 18"/></svg>
        </div>
        <div class="absolute flex items-center justify-center" class:opacity-0={mode !== AUTO_MODE}>
            <svg aria-hidden="true" class="w-5 h-5" viewBox="0 0 24 24" fill="currentColor"><path d="M12 22q-2.075 0-3.9-.788t-3.175-2.137T2.788 15.9T2 12t.788-3.9t2.137-3.175T8.1 2.788T12 2t3.9.788t3.175 2.137T21.213 8.1T22 12t-.788 3.9t-2.137 3.175t-3.175 2.138T12 22m0-2V4q-3.35 0-5.675 2.325T4 12t2.325 5.675T12 20"/></svg>
        </div>
    </button>

    <div id="light-dark-panel" class="hidden lg:block absolute transition float-panel-closed top-11 -right-2 pt-5">
        <div class="card-base float-panel p-2" role="menu">
            <button role="menuitem" class="flex transition whitespace-nowrap items-center !justify-start w-full btn-plain scale-animation rounded-lg h-9 px-3 font-medium active:scale-95 mb-0.5"
                    class:current-theme-btn={mode === LIGHT_MODE}
                    onclick={() => switchScheme(LIGHT_MODE)}
            >
                <svg aria-hidden="true" class="w-5 h-5 mr-3" viewBox="0 0 24 24" fill="currentColor"><path d="M12 15q1.25 0 2.125-.875T15 12t-.875-2.125T12 9t-2.125.875T9 12t.875 2.125T12 15m0 2q-2.075 0-3.537-1.463T7 12t1.463-3.537T12 7t3.538 1.463T17 12t-1.463 3.538T12 17m-7-4H1q-.425 0-.712-.288T0 12t.288-.712T1 11h4q.425 0 .713.288T6 12t-.288.713T5 13m18 0h-4q-.425 0-.712-.288T18 12t.288-.712T19 11h4q.425 0 .713.288T24 12t-.288.713T23 13M12 6q-.425 0-.712-.288T11 5V1q0-.425.288-.712T12 0t.713.288T13 1v4q0 .425-.288.713T12 6m0 18q-.425 0-.712-.288T11 23v-4q0-.425.288-.712T12 18t.713.288T13 19v4q0 .425-.288.713T12 24"/></svg>
                你相信光吗
            </button>
            <button role="menuitem" class="flex transition whitespace-nowrap items-center !justify-start w-full btn-plain scale-animation rounded-lg h-9 px-3 font-medium active:scale-95 mb-0.5"
                    class:current-theme-btn={mode === DARK_MODE}
                    onclick={() => switchScheme(DARK_MODE)}
            >
                <svg aria-hidden="true" class="w-5 h-5 mr-3" viewBox="0 0 24 24" fill="currentColor"><path d="M12.058 20q-3.334 0-5.667-2.333T4.058 12q0-2.97 1.992-5.172t4.85-2.67q.36-.058.65.174q.29.231.26.605q-.136 1.547.416 3.047q.552 1.5 1.716 2.665t2.665 1.716t3.047.416q.374-.03.605.26q.232.29.174.65q-.468 2.858-2.67 4.85T12.058 20m0-2q2.2 0 3.95-1.212t2.55-3.163q-1.25-.15-2.4-.637t-2.1-1.438t-1.437-2.1t-.638-2.4q-1.95.8-3.162 2.55T6.058 12q0 2.5 1.75 4.25T12.058 18"/></svg>
                拥抱黑暗吧
            </button>
            <button role="menuitem" class="flex transition whitespace-nowrap items-center !justify-start w-full btn-plain scale-animation rounded-lg h-9 px-3 font-medium active:scale-95"
                    class:current-theme-btn={mode === AUTO_MODE}
                    onclick={() => switchScheme(AUTO_MODE)}
            >
                <svg aria-hidden="true" class="w-5 h-5 mr-3" viewBox="0 0 24 24" fill="currentColor"><path d="M12 22q-2.075 0-3.9-.788t-3.175-2.137T2.788 15.9T2 12t.788-3.9t2.137-3.175T8.1 2.788T12 2t3.9.788t3.175 2.137T21.213 8.1T22 12t-.788 3.9t-2.137 3.175t-3.175 2.138T12 22m0-2V4q-3.35 0-5.675 2.325T4 12t2.325 5.675T12 20"/></svg>
                跟着系统变
            </button>
        </div>
    </div>
</div>