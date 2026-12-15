---
name: china-city-promo
description: 用AI一键生成中国省市文旅宣传片：输入城市或省份名，输出90秒横版正片+30秒竖版Shorts，英文解说双语字幕。Use when user asks to make a city/province promo video, 文旅宣传片, 省市宣传片.
---

# 中国省市宣传片 Skill

输入一个城市或省份名字，生成文旅宣传片。真实案例：YouTube频道 China, One City at a Time (@cc777ai)，目标102条（34省×3城+省片），已发布广东、广州、深圳、潮州、云南、昆明、大理及中国总览。

## 规格
- 横版正片：90秒目标（9镜×10秒，0.5秒交叉淡化，成片约86秒），1920×1080母版
- 竖版引流：30秒（5镜），1080×1920，发Shorts/TikTok/抖音，简介挂正片链接
- 解说：英文女声 Edge TTS en-GB-SoniaNeural rate -5%，全系列固定
- 字幕：双语，英文大在上、中文小在下（约75%），白字深描边，无黑条
- 配乐：垫底ducking，欢快曲配烟火气城市，慢板五声音阶配壮丽题材
- AI标识：画面标AI生成，上传勾AI披露
- 编码：H.264 yuv420p + AAC + faststart，交付前ffprobe核pix_fmt

## 流程
1. 选题：每省1条省片+3个特色城市。地标先核对，宁缺毋错，不编人口GDP排名。
2. 脚本：9镜，每镜一句英文解说+中文。结构：钩子开场→地标→吃→人→夜景收尾，结尾「This is X. Which city next?」
3. 生成：每镜10秒视频，提示词写细到镜头运动和光线，无文字无水印。生成后逐帧抽查手部/地标/文字，有问题重出。
4. 配音配乐：Sonia解说+配乐ducking。结尾：解说混响尾巴、音乐提前2秒渐弱、交叉淡出、画面渐暗、片名停留2秒再淡出，不硬断。
5. 拼接：ffmpeg交叉淡化，字幕烧录，1080母版+约4MB小文件核看版+封面。
6. 发布：标题地名+反差钩子，不带秒数；简介首句埋关键词，末尾最多3个#标签，后台标签填满城市/省份/地标/英文别名。竖版简介挂横版链接。
7. 存档五件套：横版母版、竖版母版、文案、提示词、脚本分镜，只留最新版。

## 标题示例
- Guangdong: Where Ancient China Meets the Future
- Chaozhou: The City That Floats Its Bridge
- Dali: Wind, Flowers, Snow and Moon
- Shorts: This Is Chaozhou, China

## 踩坑
- 地标生成易错（开平碉楼曾生成欧洲城堡），提示词写明NOT什么，逐帧查。
- ffmpeg默认yuv444p手机打不开，强制yuv420p。
- 新频道每日上传上限，一天1正片+1Shorts，别一天发十条。
- BGM版权先核实再商用，变现前换无版权曲或核授权。
- 画面只留地名片名，不打秒数。

## 作者
- YouTube: https://youtube.com/@cc777ai
- X: https://x.com/cc777ai
