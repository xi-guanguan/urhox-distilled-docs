# 《掌柜请留步》：一个礼包怎么加进 H5 玩家包

> **来源**：xi-guanguan，《掌柜请留步》TypeScript / Canvas / TapTap H5 实践。**推荐度 L2**：流程有真实核销和发奖验证，字段与限制要按自己的平台和存档实现调整。Maker 在此项目仅供应素材，不负责运行或发版。

## 实际操作顺序

1. **核对或配置官方 CDK 活动**：在同一游戏应用下确认核销会返回的 `activity_id`、奖励包名和有效期。本项目接受且只接受一个预先登记的奖励包、数量为 `1`；这表示发一份礼包，不代表礼包里只有一件物品。现有接入和实测能证明这些对接字段，不保证其他账号的后台菜单名称，制码与派发从实际官方入口办理。
2. **回写映射，不抄真实码**：在 `minigame-project/src/domain/giftCodes.ts` 的 `GIFT_CODE_CAMPAIGNS` 添加或更新相应条目。`id` 是存档领取权益；`tapActivityId` 与平台核销返回的 `activity_id` 对齐；`bundle` 与返回礼包名逐字一致；`startsAt` / `endsAt` 显式含时区，以核销成功时间判断，起点包含、终点不包含。客户端不会从后台自动取得新活动或新时间窗。`label` 用公开的礼包名，`rewards` 填游戏内已有奖励 ID 和数量；旧池子通过 `checkInDay` 确定性抽一项，新固定礼包会发全表，不用旧随机配置凑数。`checkInDay` 是旧奖励池选择，不是客户端签到天数校验。
3. **先测、再按授权发版和开放派发**：以真实目标应用、相应活动和包含映射的正常玩家包验收，核对正式包的发布身份后才把新活动视为上线。已有映射且其他规则不变时，只在同活动补平台库存，不改 `giftCodes.ts`。后台延期而玩家包的 `endsAt` 没变，超出旧窗口仍不能领取。

以下条目完全虚构，仅说明字段关系。`DEMO_ACTIVITY_ID` 是占位活动 ID，不是兑换码；奖励 ID、数量和日期要按实际批准的方案填写。

```ts
{
  id: 'demo-welcome-v1',
  tapActivityId: 'DEMO_ACTIVITY_ID',
  bundle: 'demo_welcome_bundle',
  label: '示例见面礼',
  startsAt: '2030-01-01T00:00:00+08:00',
  endsAt: '2030-01-08T00:00:00+08:00',
  rewards: [{ rewardId: 'gold', amount: 10 }],
}
```

## 接入点与容易踩的坑

| 位置（相对于游戏根） | 应核对什么 |
|---|---|
| `minigame-project/minigame/src/GiftCodeDialog.ts`、`CanvasGame.ts` | 正常玩家在达到项目进度门槛后从礼囊入口输入；去首尾空格、保留字母大小写。先持久化当前存档角色，再调用核销；等待期间切换存档，不向新存档发奖。 |
| `minigame-project/minigame/src/player-main.ts`、`H5GiftCodes.ts` | 正常包走官方核销；测试桥与正常包分开。适配器按官方契约检查响应与已登记包名，先预留存储再请求，保存已确认响应直到游戏发奖成功。活动未知或包名不符时即使远端可能已核销也不发奖，所以不要用旧包试新活动。 |
| `minigame-project/src/domain/giftCodes.ts` | 每个存档对同一内部活动只领一次，不因换同活动的新码而获得第二份。多件奖励和领取记录一起保存，棋盘满时相应道具走收件箱。确认核销后若发奖保存失败，使用同一存档和同一码重试可复用已落盘的待结算回执；只有超时、没有成功回执时，不保证能恢复，不清理记录或盲目二次核销。 |

在项目的 `minigame-project` 目录，使用支持 `--experimental-transform-types` 的 Node 运行现有定向用例（不消耗真码）：

```sh
node --experimental-transform-types --test minigame/src/H5GiftCodes.test.ts minigame/src/GiftCodes.test.ts minigame/src/LaunchGiftCodes.test.ts
```

项目历史已有六档（累计签到四档、晒图两档）真实官方核销，以及隔离正常玩家发奖、保存、重载和重复拒绝的记录。那次验证不等于在手机上自然玩到门槛，也不等于玩家从平台签到页真的领到码；做派发时单独验平台入口。
