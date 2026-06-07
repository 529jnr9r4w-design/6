当前版本没有内置真实昭通方言录音文件。
页面中的“方言发音”按钮使用浏览器自带 speechSynthesis 语音合成播放：
“相因，相因点嘛。这个苹果相因得很。”

如果需要真实方言音频，请录制 mp3/wav 文件后命名为 xiangyin.mp3，放入 assets/audio/ 文件夹，
并把 index.html 中 playDialect() 的 speechSynthesis 部分改为 audio 播放。
