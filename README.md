<p align="center">
  <img src="./assets/tabloop.svg" alt="Tabloop 自問自答 · Codex skill" width="840">
</p>

<p align="center">
  <strong>繁體中文</strong> &nbsp;·&nbsp; <a href="./README.en.md">English</a>
  &nbsp; · &nbsp; <a href="#安裝">安裝</a> &nbsp;·&nbsp; <a href="#怎麼玩">怎麼玩</a> &nbsp;·&nbsp; <a href="./skills/tabloop/SKILL.md">看原始指令</a>
</p>

你有沒有發現，Codex 輸入框裡的灰字有時候比它的回答還有用？

有時候我只是一路按 Tab，按著按著就把自己的問題想通了。

唯一的問題是，每次我按下 Enter，Codex 就開始長篇大論，把我的思路打斷了。

所以我做了這個 skill，讓 Codex 閉嘴。

好啦，也沒有完全閉嘴。它會回你『……』。

只有在你開始鬼打牆的時候，它才會忍不住插一句嘴。

插完嘴，它就又閉嘴了。

對了，這篇 README 就是我這樣一路按 Tab 寫出來的。

![Tabloop 操作示意：我在想這個 GIF 要用什麼範例。按了兩次 Tab，欸，等一下，這不就是了嗎？](./assets/tabloop.gif)

---

## 安裝

把這行貼進 Codex，按 <kbd>Enter</kbd>。

```text
$skill-installer https://github.com/XUENOT/tabloop/tree/main/skills/tabloop
```

對，先請它幫忙裝一個讓它閉嘴的 skill。

<details>
<summary>想自己裝？展開看 ZIP 下載和安裝步驟</summary>

下載 [tabloop.zip](https://github.com/XUENOT/tabloop/raw/refs/heads/main/tabloop.zip)，解壓縮後把整個 `tabloop` 資料夾放到 `~/.agents/skills/`。Windows 可以把 `%USERPROFILE%\.agents\skills` 貼到檔案總管的網址列。

缺哪個資料夾就先建一個。最後確認檔案在 `~/.agents/skills/tabloop/SKILL.md` 就好。

</details>

裝完找不到 `$tabloop` 的話，重開 Codex 試試看。

## 怎麼玩

在 Codex 裡打 `$tabloop`，後面接你正在想的事，按 <kbd>Enter</kbd>。

> **我**　$tabloop 我想做一個記帳 App，但我自己記帳從來沒撐過一個禮拜。
>
> **Codex**　……

好，現在看一下輸入框。

灰字剛好是你想講的，就按 <kbd>Tab</kbd>。講到一半開始亂扯，就把那段刪掉，自己接著打。想送出去就按 <kbd>Enter</kbd>。

同一串對話裡，`$tabloop` 打一次就好。

啊，如果你盯著輸入框看了半天，什麼都沒有，那就先自己打幾個字。灰字是 Codex 本來就有的，什麼時候要出來我也管不著。

> [!TIP]
> 想聽它講話了？直接說「好，換你講，我漏了什麼？」想結束就說「先停一下，關掉自問自答。」

## 所以它真的只會回「……」？

假設你剛剛一路聊下去，終於想到自己為什麼每次記帳都撐不過一個禮拜。

> **我**　每次買個東西都要在那邊選分類，久了就懶得記了。
>
> **Codex**　……

結果聊著聊著，你開始幫自己的記帳 App 設計分類。

> **我**　早餐店買的咖啡算早餐還是飲料？
>
> **Codex**　……
>
> **我**　跟蛋餅一起買就算早餐，單買就算飲料？
>
> **Codex**　……

你要是繼續研究蛋餅，它會讓你研究。

但如果你繞了老半天，還在早餐跟飲料之間選不出來，它可能就會插一句。

> **Codex**　你剛剛說嫌選分類麻煩，那這杯咖啡一定要分類嗎？
>
> **我**　啊對齁。
>
> **Codex**　……

它有在聽。你岔出去之前在煩惱什麼，它還記得。

---

## 這篇 README 是怎麼寫出來的

上面那杯咖啡是我舉的例子。下面這段是真的。

> **我**　$tabloop 我現在要為自問自答這個skill做個readme，要能吸引人不要太ai味
>
> **Codex**　……
>
> **我**　我想用「你有沒有發現，Codex 輸入框裡的灰字有時候比它的回答還有用？」當開頭
>
> **Codex**　……
>
> **我**　然後接「有時候我只是一路按 Tab，按著按著就把自己的問題想通了。」
>
> **Codex**　……

後面我就一直「然後接」、「再接」，一路接到第八句。

最後我打了這句。

> **我**　好，幫我把上面這幾句原封不動串起來，再補上安裝跟使用方式，寫成 README.md。

然後 Codex 就開始長篇大論了。

**這次是我叫它寫的。**
