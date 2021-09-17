## deno
 501  deno run hello.js

 502  deno run --allow-read read.js

 504  deno run -A read.js
# 取得目前資料Deno.cwd
```{r}
console.log('cwd=', Deno.cwd())
```
## JS
 * 擺回陣列

```{r}
list.push(fo)
```
## 等待await
```{r}
await app.listen({ port: 8000 });
```
## static網站
* 非同步函數async (ctx)/*讀檔案用(資源較慢回來又有用await)
* root找路徑 cwd當前目錄下的public
```{r}
app.use(async (ctx) => {
  console.log('path=', ctx.request.url.pathname)
  await send(ctx, ctx.request.url.pathname, {
    // root: `${Deno.cwd()}/public/`,
    root: Deno.cwd()+'/public/',
    index: "index.html",
  });
```