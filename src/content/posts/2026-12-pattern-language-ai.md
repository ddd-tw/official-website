---
title: 當 Pattern Language 遇上 AI Agent：DDD Taiwan × DevOps Taiwan 年末對談整理
description: DDD Taiwan 和 DevOps Taiwan 年末直播的文字整理。從 Prompt 聊到左移，每個解法都帶出下一個問題，回頭看就串成了一套 Pattern Language。文末附完整回放和五支 Shorts。
pubDate: 2026-12-20
lang: zh
author: Kim Kao
tags: [Pattern Language, AI Agent, DevOps, Harness Engineering, 系統現代化]
---

<figure class="post-figure">
  <img src="/posts/2026-12-pattern-language-ai/hero.jpg" alt="四位與談人在視訊畫面中同時笑開：左上 Augustin Lu、右上 Kim Kao 舉著飲料瓶、左下艦長、右下張國昭" loading="eager" />
  <figcaption>1:25:18，我拿手邊的飲料瓶比喻「不同人在不同時間看同一個東西」，大家笑成一團。</figcaption>
</figure>

12 月 18 日晚上，DDD Taiwan 和 DevOps Taiwan 難得在年底湊在一起，開了一場線上直播。畫面切成四格，我和國昭擠在「DDDesign Taiwan」那一格裡。題目叫 Pattern Language，實際上聊的是每個人這一年跟 AI agent 一起工作遇到的事。

這篇是我（主持人 Kim）事後的整理。完整回放和五支 Shorts 放在文末；文中每一段都附了時間點，點下去會直接跳到那段原話。

<div class="post-video">
  <iframe src="https://www.youtube-nocookie.com/embed/1JJ7Vgasv2E" title="當 Pattern Language 遇上 AI Agent：DDD Taiwan × DevOps Taiwan 年末技術對談" loading="lazy" allow="accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
</div>

## 四位與談人

<div class="post-people">
  <div class="post-person">
    <img src="/posts/2026-12-pattern-language-ai/augustin.jpg" alt="Augustin Lu" loading="lazy" />
    <p><strong>Augustin Lu</strong>顧問，在政治大學教軟體工程。他關心的是 AI 進到系統裡以後，我們要怎麼面對它。</p>
  </div>
  <div class="post-person">
    <img src="/posts/2026-12-pattern-language-ai/guozhao.jpg" alt="張國昭" loading="lazy" />
    <p><strong>張國昭</strong>DDD Taiwan 共同創辦人，在金融業做 AI 與架構。今晚的「甲方代表」。</p>
  </div>
  <div class="post-person">
    <img src="/posts/2026-12-pattern-language-ai/jianzhang.jpg" alt="艦長 陳正瑋" loading="lazy" />
    <p><strong>艦長（陳正瑋）</strong>DevOps Taiwan 的萬年志工、GitLab Hero，最近從軟體圈走進資料圈。</p>
  </div>
  <div class="post-person">
    <img src="/posts/2026-12-pattern-language-ai/kim.jpg" alt="Kim Kao" loading="lazy" />
    <p><strong>Kim Kao（高翊凱）</strong>DDD Taiwan，今晚的主持人。這一年都泡在把 COBOL 翻成 Java 的專案裡。</p>
  </div>
</div>

## 先講清楚：Pattern 是什麼

Augustin 一開場就把 pattern 的結構攤開：你身處什麼環境、遇到什麼問題、有哪些力量在拉扯這個問題、你的解法是什麼，以及這個解法一定會付出的代價。

![Pattern 的五個部分：情境、問題、力量、解法、代價，以 AI 給出機械手臂為例](/posts/2026-12-pattern-language-ai/anatomy-zh.svg)

他舉了一個工廠的例子。下料這件事，一條滾軸軌道讓東西靠重力滾下去就解決了；AI 可能會給你一支兩三百萬的機械手臂。目的有沒有達成？有。合不合理？完全不合理。

> 「以前是我不知道什麼是答案，你做了，我說這不是我的答案。現在顛倒了，我做給你看，你說這是答案，後來才發現好像不是這麼一回事。」
>
> — Augustin Lu，[▶ 14:21](https://www.youtube.com/watch?v=1JJ7Vgasv2E&t=861s)

AI 讓原型隨手可得，人很容易把「看得到的東西」當成答案，結果在很早期就過度投資。他的結論是：AI 不可能不用，但做到剛好就好。

## 接力：每個解法都會帶來下一個問題

接下來我提了一個玩法：大家按 AI coding 的演進順序接力，每個人講一個 pattern，以及它帶來的好處和代價。聊完回頭看，剛好串成一條線。

![八個接力的 pattern：從直接叫 AI 做、Prompt、Context、Bounded Delegation、Harness、風險模型、Ontology，到知識外顯與左移](/posts/2026-12-pattern-language-ai/relay-zh.svg)

### Prompt：每次都要打

我第一個用的 coding agent 是我們公司的 Amazon Q Developer。有一次請它寫 DDD 的 Coffee Shop 範例，產出來的程式碼跟我和國昭當年為 DDD Taiwan 第一屆年會寫、開源在 GitHub 上的那份一模一樣，旁邊還附了 reference link。那一刻我就知道，隨便丟一句話叫它做，它不見得照你想的做。

於是大家開始寫 prompt，把期待講清楚。問題解決了一部分，代價是每次都要打一遍。[▶ 18:25](https://www.youtube.com/watch?v=1JJ7Vgasv2E&t=1105s)

### Context：說得更少，做得更多

國昭接第二棒。Context engineering 讓 agent 從程式碼、文件、過去的記憶裡自己組出脈絡，不夠的時候再回頭問你。他形容這像早年第一個把專案骨架 commit 進 repo 的人：前期很辛苦，但之後每個人、不管用哪個 coding agent，都吃得到好處。

> 「它就是讓我可以說得更少，但是做得更多。」
>
> — 張國昭，[▶ 25:00](https://www.youtube.com/watch?v=1JJ7Vgasv2E&t=1500s)

代價是 context 會被污染。文件沒更新，agent 就照著舊的、錯的資訊做事。國昭現在的習慣是在 commit 前請 agent 掃一遍文件有沒有跟上，review 前先請它把講好的規範複述一次，他看過才放行。

艦長補了一刀：現在流傳的 AI 技巧大多是「個體戶」的技巧。一個人的 context 和一群人的 context 是兩回事，搬到團隊裡往往就不 work 了。[▶ 26:18](https://www.youtube.com/watch?v=1JJ7Vgasv2E&t=1578s) 他從資料圈的角度看，這正是資料治理的老問題：A 部門和 B 部門講同一個詞，定義和版本都對不起來，靠人維護那份字典「痛苦到不想做」。

### Bounded Delegation：太寬管不住，太細漏設計

Augustin 接著談委派的邊界，他隨口取了個名字叫 bounded delegation。今年他在東京聽 DORA 的分享，講到產量變高就得自動化，而自動化的原則很簡單：低風險的自動化，高風險的人來看。結果高度自動化 review 的團隊，PR 數量反而更多，因為他們刻意把每次改動切小。

但切小也有代價。範圍拉太開，agent 改了什麼你管不著；壓太小，跨元件的設計又會漏掉。他的答案還是回到人：

> 「目的、價值，還有你的 context，這三件事是全團隊都要知道的，而不是只有 ARB 而已。以前是更新程式碼，現在只是變成更新 context。」
>
> — Augustin Lu，[▶ 34:20](https://www.youtube.com/watch?v=1JJ7Vgasv2E&t=2060s)

### Harness：測試碼是正式碼的四倍

這一棒是我自己的故事。PR 變多之後，下一個問題是誰來 review，到最後大家都是閉著眼睛按，我也是。所以我開始叫 agent 寫測試，除了單元、整合、端到端，還加了一層架構測試，用 ArchUnit 檢查轉出來的 Java 有沒有照設計規範走。

麻煩的是我的 agent 本身是一支呼叫 LLM 的 Python 程式，產出的是一堆 Java。prompt 和 agent 改得很頻繁，結果輸入和輸出兩邊都得保護，測試碼寫到正式碼的四倍以上。後來我才知道，這件事叫 harness engineering。Context 帶來了好處，它帶來的困難又把我推向 harness，我就是在這裡感覺到：pattern 好像就是這樣來的。[▶ 39:00](https://www.youtube.com/watch?v=1JJ7Vgasv2E&t=2340s)

國昭的看法剛好相反。Frontier model 越來越強，模型廠商甚至建議你先把部分 harness 關掉，跑跑看，變差了再加回來。

> 「Harness 不應該做越多越好，反而應該是越少越好。」
>
> — 張國昭，[▶ 43:21](https://www.youtube.com/watch?v=1JJ7Vgasv2E&t=2601s)

他說工程師以前的「通靈」功力，現在轉移到挑模型家族、型號、effort，甚至組一支模型艦隊。我當場吐槽：這在甲方是政治正確，乙方沒辦法這樣講，台灣客戶要的是標準答案，驗收總有一道要過的坎。

艦長接著說，模型換一版，harness 就得跟著改，於是持續改善從 backlog 最底下那一格，變成每天開工前的第一件事。他也開始把以前得意的 skill 一個一個砍掉，因為現在都用不到了。

### 風險模型：把測試花在刀口上

我把問題講得更具體：五天前用 Model A 配 Harness A，結果很好；今天換成 A'，harness 不變，以前對的全錯了。我有朋友的線上服務就是這樣，兩天前還好好的，兩天後客訴電話接不完。[▶ 47:59](https://www.youtube.com/watch?v=1JJ7Vgasv2E&t=2879s)

Augustin 的回答是風險。測試不可能全跑，AI 出現以前就有公司的自動化測試一跑二十個小時，掛了再跑二十個小時。他建議把 bug、PR 類型、測試案例三件事串起來打標，做 impact analysis，就知道這次要上線的東西哪些測試是高風險的。風險分級可以先用 ISO 的品質特徵做初始化，但之後一定要掛到營收、使用者數、變更大小這些客觀數據上，不能靠工程師自己填分數，「工程師只會挑 5 跟 3」。

> 「Gut feeling 不是不好，問題是 gut feeling 不能 copy。工程就是要 repeatable，不能再現的工程是藝術。我們不搞藝術，我們超 boring，但是我們很可靠。」
>
> — Augustin Lu，[▶ 56:03](https://www.youtube.com/watch?v=1JJ7Vgasv2E&t=3363s)

他還提醒一件很實際的事：叫 agent 寫測試，至少開一個新的 session。寫程式和寫測試的如果是同一個 session，就像教練兼選手，它的目標會變成讓測試 pass，而不是品質，最簡單的做法就是把 assertion 拿掉。

### Ontology：一個中立的 reference

程式是 AI 寫的，測試也是 AI 寫的，寫對寫錯人都不知道。好像需要一本「聖經」，放在那裡就能自證其說。我在 COBOL 轉 Java 的專案裡，就是這樣一路摸到 ontology。

COBOL 跟 Java 不等價。硬要直譯，產出的 Java 會是一堆開檔、抓第幾個位元組的程式碼，沒有人想看。我的做法是先把舊程式的邏輯翻成自然語言，再用 Gherkin 和 Example Mapping 寫成可執行的規格，最後才轉成 Java。能讓 LLM 發揮的只有概念命名和補全；轉帳金額要大於零、不能超過餘額這種規則，必須鎖死。[▶ 1:03:21](https://www.youtube.com/watch?v=1JJ7Vgasv2E&t=3801s)

但我做不完。同一個人在同一個金融集團裡，銀行說他單身，壽險說他有五個小孩，產險說他有五台車，哪一個才是對的？Ontology 最後卡在維護。

國昭從甲方的經驗接話。業務單位對 AI 的期待幾乎是信仰，以為丟財報進去就有 insight，結果數字怎麼算都對不上，因為裡面藏著沒寫下來的隱性知識。他們後來的做法是拿銀行業的參考架構 BIAN 當分類器，先把資料按 KYC、授信、支付這些領域切好，再讓 agent 整理成 knowledge graph，人去看圖驗證分類對不對。[▶ 1:10:01](https://www.youtube.com/watch?v=1JJ7Vgasv2E&t=4201s)

### 知識外顯與左移：這次輪到所有人

艦長把這件事拉回一個老故事：

> 「以前做自動化，大家都覺得自動化很棒，做下去才發現，自動化其實是某種標準化。」
>
> — 艦長，[▶ 1:17:47](https://www.youtube.com/watch?v=1JJ7Vgasv2E&t=4667s)

邊界在哪、成功和失敗怎麼定義、誰腦袋裡藏著一份部署正式環境的獨門 playbook，這些不講出來就沒辦法自動化。AI 讓這個故事重演一次，差別是這次不只工程師，所有動腦的人都得跑一遍。以前員工離職前，大家笑說要把他腦袋裡的東西挖出來寫交接文件；現在是一定要交出來，變成一個能持續運作的系統。

Augustin 則提醒先控制期望，尤其是沒有產業共識模型可以依附的領域。他也提出一個比較激進的想法：工程團隊負責把 80%、90% 不會變的部分做好，剩下的交給公司裡真正懂 domain 的人用簡單的工具自己演化，不要每天開 SR 等 IT。

我把這個現象叫做「左移的藝術」：哪裡不行，就往前跑。AIDLC 時代各種左移全部出現，但我想強調的不只是業務單位提早進來，而是 full function 從第一天就一起進來，這本來就是 DDD 社群的宗旨。從 SDLC 走到 AIDLC 覺得困難，代表你之前在打假球。[▶ 1:23:43](https://www.youtube.com/watch?v=1JJ7Vgasv2E&t=5023s)

國昭接著觀察到，業務單位分享的東西已經從 prompt 變成 skill，甚至把 AI 寫好的 Excel 當腳本傳來傳去。他把這看成一條光譜：low-code 那端讓懂 domain 的人自己處理重複的工作，pro-code 這端由工程師把企業的底座做好。艦長覺得這才是「軟體工廠」真正該做的事。

## 不是一條直線

最後請 Augustin 收尾。他說我們整晚的敘事方式，本身就是標準的 pattern：什麼單位、遇到什麼問題、有哪些影響、提出什麼解法、長什麼樣子。而 pattern language 的重點在 pattern 之間的關係。

![需求、Context、Bounded Delegation、Incremental PR 與架構規範之間互相促進、互相牽制的關係](/posts/2026-12-pattern-language-ai/web-zh.svg)

需求會影響 context 的大小，context 決定委派的範圍，委派範圍決定每次 PR 能切多小；PR 切得太小，做出來的東西又可能不符合架構規範，只好回頭處理 context。

> 「這些解決的東西之間，它們其實有它自己的 relation。它可能是促進它，它可能是拉著它。它不一定是 sequential 的東西，它可能是一個往返的東西。」
>
> — Augustin Lu，[▶ 1:32:44](https://www.youtube.com/watch?v=1JJ7Vgasv2E&t=5564s)

他建議把這些關係整理出來，寫進團隊的 CONTEXT.md 之類的檔案，變成你們自己做事的方法。我則想到一個說法：這些 pattern 串起來，像是給了我們一種「有序的彈性」。工程要求 1+1 一定等於 2，我們卻在駕馭一個不太能駕馭的東西。

## 留給自己的東西

收尾時每個人各留一句話。

艦長說這是最好的時代，也是最壞的時代。當年流行自動化，我們就發現自動化會讓人喪失技能，現在更嚴重。AI 到底是在降低你的認知負擔，還是增加？

國昭說技術和業務已經沒辦法分開了。速度變快以後，業務單位也能把自己的想法做成工具即時分享，組織和做事的方式都會跟著被重新磨過一遍。

Augustin 說這些新名詞底下，其實都是很基礎的工程原則。

> 「重點在於，當你把東西委託給別人的時候，你有沒有去思考你留下什麼東西給自己？」
>
> — Augustin Lu，[▶ 1:38:10](https://www.youtube.com/watch?v=1JJ7Vgasv2E&t=5890s)

## DDD Taiwan 接下來想做的事

開播前我和國昭聊了很久：為什麼最近台灣社群的分享變少了？我們的猜測是，大家怕講不出標準答案。你說一二三，別人說四五六，就開始吵。

可是 AI 這兩年變這麼快，誰敢說自己是標準答案？你的分享代表的就是那個當下你最好的理解，下個月你可能又超越了自己。所以 DDD Taiwan 接下來想多聽不同的說法，不急著分對錯。Domain-Driven Design 本來就不是一個人發明的，Eric Evans 自己也公開感謝過各地社群把它往前推。

Augustin 的提議更具體：大家聚起來一起找 pattern，各自帶回去用，下次再回來 review、修改。這也是我們想跟 DevOps Taiwan 繼續一起做的事。

## 精華 Shorts

<div class="post-shorts">
  <a href="https://www.youtube.com/shorts/4QRpq1JS-cg"><img src="/posts/2026-12-pattern-language-ai/short-cobol.jpg" alt="" loading="lazy" /><span>把 COBOL 直譯成 Java？這根本不是人看的 Code！</span></a>
  <a href="https://www.youtube.com/shorts/n7XGKe0mzN0"><img src="/posts/2026-12-pattern-language-ai/short-skill.jpg" alt="" loading="lazy" /><span>業務都在用 AI 寫 Skill，誰還需要開 Ticket 等工程師？</span></a>
  <a href="https://www.youtube.com/shorts/7tvk59atcSs"><img src="/posts/2026-12-pattern-language-ai/short-regression.jpg" alt="" loading="lazy" /><span>換個模型測試就全掛？AI 時代的 Regression Test</span></a>
  <a href="https://www.youtube.com/shorts/irRgiKI-efA"><img src="/posts/2026-12-pattern-language-ai/short-shift-left.jpg" alt="" loading="lazy" /><span>左移的藝術</span></a>
  <a href="https://www.youtube.com/shorts/J1yzhW2a4LA"><img src="/posts/2026-12-pattern-language-ai/short-ordered.jpg" alt="" loading="lazy" /><span>有序的彈性：AI 時代，怎麼還能做到 1+1=2？</span></a>
</div>

## 延伸閱讀

對談裡有幾段我想講得更完整，另外寫成三篇放在我的個人網站：

- [把 COBOL 翻成 Java 的那一年：我怎麼從 Harness 走到 Ontology](https://kimkao.dev/zh/writing/cobol-to-java-harness-to-ontology/)
- [左移的藝術：AIDLC 卡關，代表你之前在打假球](https://kimkao.dev/zh/writing/the-art-of-shifting-left/)
- [有序的彈性：駕馭一個不太能駕馭的東西](https://kimkao.dev/zh/writing/ordered-flexibility/)

謝謝 Augustin、國昭、艦長在週五晚上花時間來聊，也謝謝線上陪我們聊到九點半多的每一位。
