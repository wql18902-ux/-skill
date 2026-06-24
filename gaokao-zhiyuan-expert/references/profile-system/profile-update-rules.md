# 考生画像更新规则

当用户在会话中说"记住：……""更新一下：……""我是……的""我以后想……"等表达个人信息变化时，更新考生画像。

## 更新映射表

| 用户语句模式 | 更新字段 | 示例 |
|---|---|---|
| "记住：我喜欢计算机" | `major_profile.interest_list` | 追加 `{field:"计算机", level:80, reason:"用户自述"}` |
| "记住：我数学很差" | `major_profile.ability.weak` | 追加 "数学" |
| "记住：我不想出省" | `city_profile.family_distance` | 改为 "仅限省内" |
| "记住：父母更看学校牌子" | `family_opinion.concerns` | 追加 "院校档次" |
| "记住：我决定专业优先" | `decision_weights` | 改为 `major=50, college=25, city=25, source=user-confirmed` |
| "记住：我色弱" | `basic.special_limits` | 追加 "色弱" |

## 变更日志

每次更新在 `notes` 数组追加：

```json
{"time": "2026-06-23T14:20", "field": "major_profile.interest_list", "change": "新增：人工智能方向兴趣"}
```

## 判断不了时

直接问用户："这条信息你想更新到兴趣方向、能力评估、城市偏好，还是家庭意见？"
