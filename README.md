> [!WARNING]
> **Repository Moved / 專案已搬遷**
> 
> This repository has been archived(?) and is no longer maintained. Please visit the new repository for the latest updates and to open new issues:
> 本儲存庫已封存並停止維護，請前往新儲存庫獲取最新更新或回報問題：
> 
> 🔗 **New Repository / 新專案連結**: [https://github.com/rplus/pokemongo-shiny/](https://github.com/rplus/pokemongo-shiny/)

---

# svelte app

This is a project template for [Svelte](https://svelte.dev) apps. It lives at https://github.com/sveltejs/template.

## Get started

Install the dependencies & copy assets to public folder...

```bash
make init;
```

...then start [Rollup](https://rollupjs.org):

```bash
npm run dev
```

Navigate to [localhost:5000](http://localhost:5000). You should see your app running. Edit a component file in `src`, save it, and reload the page to see your changes.


## Deploying to the web

```bash
make deploy
```

ps:  
`deploy` task will run 3 tasks:
* `updateTime`: update time string in page header
* `build`: build js
* `build-sw`: update service worker for PWA
