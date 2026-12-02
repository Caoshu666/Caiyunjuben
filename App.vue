<script>
	import { useGame } from './composables/useGame.js'

	/** 把「回到首页」的兜底逻辑抽出来，页面级 onShow 与 App 级 onShow 共用同一套判断 */
	function resetToHomeOnEnter() {
		try {
			const g = useGame()
			const ph = g.state && g.state.phase
			// 隐私页 / 首屏加载 / 已经在首页时都不用动；
			// 其余（答题、建号、阶段、结算、结局、结果、图鉴）一律收回首页
			if (ph && ph !== 'boot' && ph !== 'privacy' && ph !== 'home') {
				g.actions.goHome()
			}
		} catch (e) {
			/* 引擎还没就绪时忽略，等页面 onShow 再处理 */
		}
	}

	export default {
		onLaunch: function () {
			// 引擎的初始化放在 composables/useGame.js 里按需触发，
			// 这里只留生命周期日志，避免启动时做重活拖慢首屏。
			if (typeof console !== 'undefined') {
				console.log('[WS] App Launch')
			}
		},
		onShow: function () {
			/*
			 * 每次进入 / 回到小程序都收回到首页。
			 *
			 * 玩到一半退出、再从别的链接打开时，热启动不会重建页面，单例里的
			 * 游戏状态还停在上一局的残局（阶段 / 结算页）—— 表现就是「没回首页，
			 * 而且所有按钮都点不动」。统一收回首页后，残局被替换成干净的首页，
			 * 同时进度不丢：阶段进度在存档里，首页会显示「继续上次的人生」。
			 */
			resetToHomeOnEnter()
		},
		onHide: function () {
			// 退到后台时引擎已经在每次抉择后写过存档，这里不用再存一次
		}
	}
</script>

<style lang="scss">
	/*
		全局样式。注意这里【不用】scoped —— uni-app 的 App.vue 全局样式
		会作用到所有页面，正好用来统一底色与字体。
		（各界面自己的样式都写在组件内且带 scoped，不会互相污染。）

		$ws-* 变量来自 uni.scss —— uni-app 会把它自动注入每个组件的
		<style lang="scss"> 块，所以这里不需要 import。
	*/

	page {
		background-color: $ws-bg;
		/* 与 utils/canvas-kit.js 里的 FONT_FAMILY 保持一致 */
		font-family: 'PingFang SC', 'Microsoft YaHei', 'Hiragino Sans GB', sans-serif;
		color: $ws-ink;
	}

	/* 关闭小程序端长按选中文字，避免像「网页」而不像「游戏」 */
	text {
		user-select: none;
		-webkit-user-select: none;
	}
</style>

<!--
	按压反馈的统一入口。

	为什么这些类要放在全局而不是各自的组件里：
	它们通过 hover-class 在运行时动态添加，而 scoped 样式靠 [data-v-xxx]
	属性选择器匹配，动态加上的类名在部分小程序端匹配不稳。
	集中放在这里，也不必给每个用到的地方重复写一遍。
-->
<style>
	.ws-tap--hover,
	.ws-btn--hover {
		opacity: 0.82;
		transform: scale(0.985);
	}
</style>
