# Agentize People

這個 Claude Code 外掛程式會按十二位名人的思路，回答你的問題。

| 範疇 | 人物 |
|---|---|
| 商業與投資 | 李嘉誠、馬斯克、芒格、畢菲特、貝索斯、達里奧、孫宇晨 |
| 政治 | 李光耀、特朗普 |
| 科學、哲學與兵法 | 費曼、蘇格拉底、孫子 |

每個人物都根據他本人寫過、說過或認可的原則作答。每條原則都附上出處和年份，也寫明甚麼時候適用、甚麼時候失效。如果他從未處理過你這類問題，答案會照樣說明，並告訴你哪一條原則是引申出來的。

蘇格拉底沒有留下著作，《孫子兵法》的作者是誰也無法證實，所以這兩位依據的是別人的記載，答案會註明。

**這是非官方的模擬。** 這些人物都沒有參與，也沒有認可或授權。答案是我們對公開紀錄的解讀，不能當作本人的說話，也不是投資建議。

## 安裝

在 Claude Code 內輸入：

```
/plugin marketplace add 0xnicholasy/agentize-people-skills
/plugin install agentize-people@agentize-people
```

在終端機輸入：

```
claude plugin marketplace add 0xnicholasy/agentize-people-skills
claude plugin install agentize-people@agentize-people
```

## 使用

問一個人：

```
/agentize-people:li-ka-shing 朋友想我拿三分之一積蓄入股他的餐廳，應該答應嗎？
```

同時問幾個人，看看他們在哪裡有分歧。你可以指定人選，也可以讓它挑四位：

```
/agentize-people:council 我們六成收入來自同一個客戶，對方要求減價兩成才續約。
```

研究一位新人物：

```
/agentize-people:analyze-person 居里夫人
```

用中文問就用中文答，用英文問就用英文答。計劃需要第二意見時，Claude 也可以把人物當作 agent 使用，預設用 Sonnet 模型。

答案分六部分：結論、理由、本人遇過最相近的決定、用到的原則和編號、甚麼情況會改變結論，以及你的問題與紀錄有多接近。想看某條原則的證據和連結，可以按編號在該人物的 `references/` 資料夾查找。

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

## 能力分數

`profile.json` 有六項分數，由 1 到 10，是我們按 [`rubric.md`](skills/analyze-person/references/rubric.md) 的標準作出的解讀。分數與財富、名氣和品格無關。

## 更正和移除

如果出處讀錯了、引文有誤，或者你擁有當中的內容並希望移除，請[提出 issue](https://github.com/0xnicholasy/agentize-people-skills/issues)。

## 授權

我們自己的內容採用 [MIT 授權](LICENSE)。引文屬於原作者和出版社，不在授權範圍之內。
