# jp-slang-dict

CyIME 插件「日语流行语联想」的在线词库。

- `slang.json`：JSON 对象，键 = 平假名读音，值 = 表记。插件在设置页点「更新在线词库」时拉取这个文件。
- v1 来源：dic-nico-intersection-pixiv（ニコニコ大百科 × ピクシブ百科事典 IME 辞書，MIT）筛选子集（汉字+片假名混合表记、短词优先）+ 手工流行语条目由插件内置词表兜底。
- 维护：由 Rikka（Muse）通过 GitHub API 更新；用户碰到打不出的词截图反馈后追加。
