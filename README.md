<!-- ===================== HEADER ===================== -->
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=200&section=header&text=Hi%2C%20I'm%20Ishan&fontSize=50&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=Developer%20%7C%20Learner%20%7C%20Builder&descSize=18&descAlignY=58" alt="header" width="100%"/>

<a href="https://github.com/Ik-15">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3000&pause=1000&color=36BCF7&center=true&vCenter=true&width=600&lines=Welcome+to+my+GitHub+profile+%F0%9F%91%8B;I+love+building+cool+things;Always+learning%2C+always+shipping+%F0%9F%9A%80" alt="Typing SVG" />
</a>

<br/>

<img src="https://komarev.com/ghpvc/?username=Ik-15&label=Profile%20Views&color=0e75b6&style=flat" alt="profile views"/>
<a href="https://github.com/Ik-15?tab=followers"><img src="https://img.shields.io/github/followers/Ik-15?label=Followers&style=flat&logo=github&color=2c5364" alt="followers"/></a>
<a href="https://github.com/Ik-15?tab=repositories"><img src="https://img.shields.io/badge/Repositories-View%20All-blue?style=flat&logo=github" alt="repositories"/></a>

</div>

---

## 👨‍💻 About Me

- 📍 Based in Delhi
- 🚀 Building web apps with JavaScript, HTML and React
- 🌍 I like projects with real-world impact: sustainable fashion (**Re-wear**), blood donation (**RakthMitra**) and financial safety for women
- 🏁 Built the website for the **Devcation Hack 'N'** hackathon
- 🤝 Open to collaborating on interesting projects

---

## 🛠️ Tech Stack

<div align="center">

<!-- Edit the list after ?i= (names separated by commas). All icons: https://skillicons.dev -->
<img src="https://skillicons.dev/icons?i=html,css,js,react,git,github,vscode&theme=dark" alt="skills"/>

</div>

---

## 🚀 Featured Projects

<div align="center">

<a href="https://github.com/Ik-15/Re-wear">
  <img src="https://github-readme-stats.vercel.app/api/pin/?username=Ik-15&repo=Re-wear&theme=tokyonight&hide_border=true" alt="Re-wear"/>
</a>
<a href="https://github.com/Ik-15/RakthMitra">
  <img src="https://github-readme-stats.vercel.app/api/pin/?username=Ik-15&repo=RakthMitra&theme=tokyonight&hide_border=true" alt="RakthMitra"/>
</a>
<br/>
<a href="https://github.com/Ik-15/Financial-Abuse-Detection-for-Womens">
  <img src="https://github-readme-stats.vercel.app/api/pin/?username=Ik-15&repo=Financial-Abuse-Detection-for-Womens&theme=tokyonight&hide_border=true" alt="Financial Abuse Detection for Women"/>
</a>
<a href="https://github.com/Ik-15/promptwars">
  <img src="https://github-readme-stats.vercel.app/api/pin/?username=Ik-15&repo=promptwars&theme=tokyonight&hide_border=true" alt="promptwars"/>
</a>

</div>

---

## 📊 GitHub Analytics

<div align="center">

<img height="180" src="https://github-readme-stats.vercel.app/api?username=Ik-15&show_icons=true&theme=tokyonight&hide_border=true&include_all_commits=true&count_private=true" alt="GitHub stats"/>
<img height="180" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Ik-15&layout=compact&theme=tokyonight&hide_border=true&langs_count=8" alt="Top languages"/>

</div>

### 🔥 Contribution Streak

<div align="center">

<img src="https://streak-stats.demolab.com/?user=Ik-15&theme=tokyonight&hide_border=true" alt="GitHub streak"/>

</div>

### 📈 Contribution Activity Graph

<div align="center">

<img src="https://github-readme-activity-graph.vercel.app/graph?username=Ik-15&theme=tokyo-night&hide_border=true&area=true&custom_title=Contribution%20Graph" alt="Activity graph" width="100%"/>

</div>

### 🏆 Trophies

<div align="center">

<img src="https://github-profile-trophy.vercel.app/?username=Ik-15&theme=tokyonight&no-frame=true&no-bg=true&row=1&column=7&margin-w=10" alt="Trophies"/>

</div>

<!-- ============ OPTIONAL: SNAKE ANIMATION ============
  1. Add the file .github/workflows/snake.yml (included separately)
  2. Repo > Actions > "Generate Snake" > Run workflow (wait until it turns green)
  3. Then delete the first and last lines of this block (the comment start and end markers)

<div align="center">
<img src="https://raw.githubusercontent.com/Ik-15/Ik-15/output/github-snake.svg" alt="Snake animation" width="100%"/>
</div>
-->

---

## 🌐 Connect With Me

<div align="center">

<a href="https://www.linkedin.com/in/ishan-kamra-13aaaa334"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
<a href="https://github.com/Ik-15"><img src="https://img.shields.io/badge/GitHub-Ik--15-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/></a>

</div>

<br/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,100:0f2027&height=100&section=footer" alt="footer" width="100%"/>
name: Generate Snake

on:
  schedule:
    - cron: "0 0 * * *"
  workflow_dispatch:
  push:
    branches:
      - main

permissions:
  contents: write

jobs:
  generate:
    runs-on: ubuntu-latest
    steps:
      - uses: Platane/snk/svg-only@v3
        with:
          github_user_name: ${{ github.repository_owner }}
          outputs: |
            dist/github-snake.svg
            dist/github-snake-dark.svg?palette=github-dark

      - uses: crazy-max/ghaction-github-pages@v3.1.0
        with:
          target_branch: output
          build_dir: dist
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
