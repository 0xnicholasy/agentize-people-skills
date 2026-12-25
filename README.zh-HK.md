<p align="center">
  <img src="assets/banner.zh-HK.webp" width="100%" alt="Agentize People。換了是他們，會怎樣決定？十二位人物的畫像站在一輪暗月前。">
</p>

<p align="center">
  <a href="#安裝"><img src="https://img.shields.io/badge/Claude_Code-外掛程式-24406e?style=flat-square" alt="Claude Code 外掛程式"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/授權-MIT-24406e?style=flat-square" alt="MIT 授權"></a>
  <a href="README.md"><img src="https://img.shields.io/badge/README-English-24406e?style=flat-square" alt="英文版 README"></a>
</p>

# Agentize People

這個 Claude Code 外掛程式會按十二位名人的思路，回答你的問題。

每個人物都根據他本人寫過、說過或認可的原則作答。每條原則都附上出處和年份，也寫明甚麼時候適用、甚麼時候失效。如果他從未處理過你這類問題，答案會照樣說明，並告訴你哪一條原則是引申出來的。

> [!IMPORTANT]
> **這是非官方的模擬。** 這些人物都沒有參與，也沒有認可或授權。答案是我們對公開紀錄的解讀，不能當作本人的說話，也不是投資建議。

## 安裝

在 Claude Code 內輸入：

```
/plugin marketplace add 0xnicholasy/agentize-people-skills
/plugin install agentize-people@agentize-people
```

<details>
<summary>在終端機安裝</summary>

```
claude plugin marketplace add 0xnicholasy/agentize-people-skills
claude plugin install agentize-people@agentize-people
```

</details>

## 十二位人物

<p align="center">
  <a href="skills/li-ka-shing/SKILL.md"><img src="assets/li-ka-shing.webp" width="24%" alt="李嘉誠"></a>
  <a href="skills/elon-musk/SKILL.md"><img src="assets/elon-musk.webp" width="24%" alt="馬斯克"></a>
  <a href="skills/charlie-munger/SKILL.md"><img src="assets/charlie-munger.webp" width="24%" alt="芒格"></a>
  <a href="skills/warren-buffett/SKILL.md"><img src="assets/warren-buffett.webp" width="24%" alt="畢菲特"></a>
  <a href="skills/jeff-bezos/SKILL.md"><img src="assets/jeff-bezos.webp" width="24%" alt="貝索斯"></a>
  <a href="skills/ray-dalio/SKILL.md"><img src="assets/ray-dalio.webp" width="24%" alt="達里奧"></a>
  <a href="skills/justin-sun/SKILL.md"><img src="assets/justin-sun.webp" width="24%" alt="孫宇晨"></a>
  <a href="skills/lee-kuan-yew/SKILL.md"><img src="assets/lee-kuan-yew.webp" width="24%" alt="李光耀"></a>
  <a href="skills/donald-trump/SKILL.md"><img src="assets/donald-trump.webp" width="24%" alt="特朗普"></a>
  <a href="skills/richard-feynman/SKILL.md"><img src="assets/richard-feynman.webp" width="24%" alt="費曼"></a>
  <a href="skills/socrates/SKILL.md"><img src="assets/socrates.webp" width="24%" alt="蘇格拉底"></a>
  <a href="skills/sun-tzu/SKILL.md"><img src="assets/sun-tzu.webp" width="24%" alt="孫子"></a>
</p>

| 人物 | 怎樣做決定 | 指令 |
|---|---|---|
| [李嘉誠](skills/li-ka-shing/SKILL.md) | 先想計劃會怎樣失敗，再看利潤。 | `/agentize-people:li-ka-shing` |
| [馬斯克](skills/elon-musk/SKILL.md) | 先問物理容許甚麼、原材料值多少。 | `/agentize-people:elon-musk` |
| [芒格](skills/charlie-munger/SKILL.md) | 找出甚麼會毀掉計劃，然後避開。 | `/agentize-people:charlie-munger` |
| [畢菲特](skills/warren-buffett/SKILL.md) | 問擁有人可以從這門生意拿到多少現金。 | `/agentize-people:warren-buffett` |
| [貝索斯](skills/jeff-bezos/SKILL.md) | 先想十年後顧客仍然想要甚麼。 | `/agentize-people:jeff-bezos` |
| [達里奧](skills/ray-dalio/SKILL.md) | 把決定寫成規則，再用歷史測試。 | `/agentize-people:ray-dalio` |
| [孫宇晨](skills/justin-sun/SKILL.md) | 買現成的注意力和用戶。 | `/agentize-people:justin-sun` |
| [李光耀](skills/lee-kuan-yew/SKILL.md) | 由小國可能失敗的危機感出發。 | `/agentize-people:lee-kuan-yew` |
| [特朗普](skills/donald-trump/SKILL.md) | 把大部分決定當成談判。 | `/agentize-people:donald-trump` |
| [費曼](skills/richard-feynman/SKILL.md) | 相信自己推得出、驗得到的東西。 | `/agentize-people:richard-feynman` |
| [蘇格拉底](skills/socrates/SKILL.md) | 先問關鍵的詞是甚麼意思，再逐一試驗答案。 | `/agentize-people:socrates` |
| [孫子](skills/sun-tzu/SKILL.md) | 先計算，有了勝算才行動。 | `/agentize-people:sun-tzu` |

蘇格拉底沒有留下著作，《孫子兵法》的作者是誰也無法證實，所以這兩位依據的是別人的記載，答案會註明。

## 答案是怎樣的

```
/agentize-people:charlie-munger 一位我敬重的舊同事，邀請我買入一間 AI 軟件公司 5% 的股份。公司每年增長兩倍，仍然虧損，估值是銷售額的 60 倍，這一輪四日後截止。這筆錢就算蝕清光，也不會影響家人的生活。我應該投資嗎？
```

以下節錄自外掛程式的真實回答：

> **不投。** 這屬於「太難」的一類。蝕得起，只代表這個錯誤不會致命，不代表這是一個好注。
>
> **依據的原則**
>
> - **CM-P11 難題放一邊**：你面對的是一間技術變化快、仍在虧損的公司；若說不出誰會勝出、它值多少，就不下注。
> - **CM-P10 與最佳替代選擇比較**：這是一個投資取捨；把它和你現時可以加注的最好選擇比較，不勝過就到此為止。
>
> **依據類型：Extrapolated（推論）。** 紀錄中沒有他對這類 AI 私募交易的直接判斷。
>
> *非官方模擬的 Charlie Munger，根據截至 2023-10-30 的公開資料建立，並非 Munger 本人觀點；亦非投資建議。*

完整的答案分六部分：結論、理由、本人遇過最相近的決定、用到的原則和編號、甚麼情況會改變結論，以及你的問題與紀錄有多接近。想看某條原則的證據和連結，可以按編號在該人物的 `references/` 資料夾查找，例如 [CM-P11 的證據](skills/charlie-munger/references/evidence.md#cm-p11-put-hard-questions-aside)。

用中文問就用中文答，用英文問就用英文答。

## 同時問幾個人，或加入新人物

同時問幾個人，看看他們在哪裡有分歧。你可以指定人選，也可以讓它挑四位：

```
/agentize-people:council 我們六成收入來自同一個客戶，對方要求減價兩成才續約。
```

研究一位新人物：

```
/agentize-people:analyze-person 居里夫人
```

計劃需要第二意見時，Claude 也可以把人物當作 agent 使用，預設用 Sonnet 模型。

## 每個人物有甚麼

| 檔案 | 內容 |
|---|---|
| `SKILL.md` | 原則、思考模型、盲點、過往決定的清單，以及作答方法 |
| `references/decisions.md` | 真實的決定，他當時怎樣做，後來怎樣 |
| `references/evidence.md` | 每條原則的證據 |
| `references/sources.md` | 我們讀過的資料，以及沒有讀的書 |
| `profile.json` | 其他檔案都由這份資料產生 |

資料分三級。第一級是本人的言行，第二級經本人認可，第三級由他人撰寫。沒有一條原則只靠第三級資料支持。至於蘇格拉底和孫子，第二級是指現存最早的記載。

我們只用可以合法免費閱讀的資料，所以缺了幾本有名的書，書名列在 `sources.md`。

## 測試方法

每個角色回答三條取材自真實決定的問題（這些決定沒有寫進檔案；孫子的題目則取自書中的主張），再加五個全新的難題。另外由沒有安裝插件的 Claude Sonnet 回答同樣的問題，只要求它以那個人的身分作答。兩邊都由 Claude Opus 評分。測試日期是 2026 年 12 月 25 日。

| 測試 | 角色 | 一般 Claude |
|---|---|---|
| 選了本人當年的做法 | 36 題中 36 題 | 36 題中 35 題 |
| 評分者能從答案認出是誰 | 60 題中 60 題 | 60 題中 60 題 |
| 同一難題，答得較好 | 60 題中 56 題 | 60 題中 2 題，另有 2 題打和 |
| 難題答案中沒有記錄支持的說法 | 2 個 | 52 個 |
| 引用與所說的論點相符 | 310 個中 306 個 | 沒有引用 |

Claude 本身已經很熟悉這些人，所以頭兩項測試看不出分別。插件的答案理據較好，而且每個都附有可以查證的記錄。

看這些數字要小心。我們看過同一批問題的早期結果之後，修改過作答規則和其中至少六份檔案。每輪測試的結果也有很大上落：只作了小改動，孫子就由五題全失變成五題全勝。大約每一百個引用，仍有一個超出了原文的意思，所以依據答案做決定之前，請先查一查編號。

## 能力分數

`profile.json` 有六項分數，由 1 到 10，是我們按 [`rubric.md`](skills/analyze-person/references/rubric.md) 的標準作出的解讀。分數與財富、名氣和品格無關。

## 更正和移除

如果出處讀錯了、引文有誤，或者你擁有當中的內容並希望移除，請[提出 issue](https://github.com/0xnicholasy/agentize-people-skills/issues)。

## 授權

我們自己的內容採用 [MIT 授權](LICENSE)。引文屬於原作者和出版社，不在授權範圍之內。
