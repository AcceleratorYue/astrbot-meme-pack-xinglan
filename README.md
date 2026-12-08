# 星澜表情包

星澜（星海 ミラ / Hoshiumi Mira）的 Q 版贴纸表情包，供
[AstrBot 表情包管理器](https://github.com/anka-afk/astrbot_plugin_meme_manager) 使用。

- 28 张，1024×1024，RGBA 透明底，白色贴纸描边
- 二头身 Q 版比例，中文大字文案
- 按 9 个聊天语义分类

## 安装

在 AstrBot 面板「表情包管理器 → 资源广场」，用仓库地址安装：

| 字段 | 填写 |
| --- | --- |
| 仓库 | `AcceleratorYue/astrbot-meme-pack-xinglan` |
| 分支或版本 | `main` 或 `v1.0.0` |
| 子路径 | `.` |

也可以在本仓库 Releases 下载 zip，走「设置中心 → 导入与备份 → 导入表情包压缩包」。

> 装好后记得去「设置中心 → 使用规则」把它设为默认或绑定会话/人格，
> 否则聊天不会自动用这个包。

## 分类

| 分类 | 描述 |
| --- | --- |
| `greeting` | 用于打招呼、报到、回应呼唤、确认收到、道谢等日常应答。 |
| `happy` | 用于开心、庆祝、夸奖、加油打气、收工道辛苦。 |
| `affection` | 用于表达喜欢、贴贴、害羞、比心等亲昵互动。 |
| `confused` | 用于疑惑、没听懂、无语、让对方等一下。 |
| `sleep` | 用于睡觉、犯困、摸鱼躺平、暂时离线。 |
| `angry` | 用于生气、抗议、傲娇赌气；不用于真实冲突。 |
| `sad` | 用于委屈、想哭、示弱求安慰。 |
| `teasing` | 用于得意、撒娇求助、开溜、俏皮调侃。 |
| `food` | 用于吃饭、饿了、投喂等吃喝话题。 |

## 文件清单

| 分类 | 文件 | 文案 |
| --- | --- | --- |
| `greeting` | `memes/greeting/11_zaoan.png` | 早安 |
| `greeting` | `memes/greeting/23_laile.png` | 来了！ |
| `greeting` | `memes/greeting/03_ding.png` | 盯—— |
| `greeting` | `memes/greeting/14_shoudao.png` | 收到 |
| `greeting` | `memes/greeting/19_xiexieni.png` | 谢谢你 |
| `happy` | `memes/happy/18_haoye.png` | 好耶！ |
| `happy` | `memes/happy/15_xiaosi.png` | 笑死 |
| `happy` | `memes/happy/01_jiayou.png` | 加油！ |
| `happy` | `memes/happy/28_xinkula.png` | 辛苦啦 |
| `affection` | `memes/affection/25_tietie.png` | 贴贴 |
| `affection` | `memes/affection/26_xihuanni.png` | 喜欢你 |
| `affection` | `memes/affection/04_haixiu.png` | 害羞 |
| `affection` | `memes/affection/06_xindong.png` | （无字） |
| `confused` | `memes/confused/13_a.png` | 啊？ |
| `confused` | `memes/confused/07_sikaozhong.png` | 思考中 |
| `confused` | `memes/confused/09_wuyu.png` | 无语 |
| `confused` | `memes/confused/02_dengyixia.png` | 等一下 |
| `sleep` | `memes/sleep/08_wanan.png` | 晚安 |
| `sleep` | `memes/sleep/10_haokun.png` | 好困 |
| `sleep` | `memes/sleep/20_moyuzhong.png` | 摸鱼中 |
| `angry` | `memes/angry/17_zhaomao.png` | 炸毛啦 |
| `angry` | `memes/angry/22_heng.png` | 哼！ |
| `sad` | `memes/sad/05_wuwuwu.png` | 呜呜呜 |
| `sad` | `memes/sad/24_weiqu.png` | 委屈 |
| `teasing` | `memes/teasing/12_deyi.png` | 得意 |
| `teasing` | `memes/teasing/21_baituola.png` | 拜托啦 |
| `teasing` | `memes/teasing/27_liule.png` | 溜了 |
| `food` | `memes/food/16_ee.png` | 饿饿 |

## 目录结构

```
manifest.json        包元信息与分类表
memes_data.json      分类描述（兼容旧读取）
memes/<分类>/        28 张图片
previews/            封面与总览图
```

## 许可

素材版权归作者所有，保留所有权利；未经许可不得商用或二次分发。
详见 [LICENSE](LICENSE)。
