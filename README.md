# Universal-Video-Player
Ad-free online video search and player
const $ = (s) => document.querySelector(s);
const video = $("#player"), iframe = $("#embedPlayer"), empty = $("#playerEmpty"), grid = $("#videoGrid"), statusEl = $("#status");
let results = [], activeTab = "results", hls = null;
const read = (k) => { try { return JSON.parse(localStorage.getItem(k) || "[]"); } catch { return []; } };
const write = (k,v) => { try { localStorage.setItem(k, JSON.stringify(v)); } catch { setStatus("浏览器存储空间不足，无法保存记录。"); } };
const historyItems = () => read("uvp-history"), favorites = () => read("uvp-favorites");
const esc = (s="") => String(s).replace(/[&<>"']/g, c => ({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));
function setStatus(s){statusEl.textContent=s}
function formatDuration(sec){if(!Number.isFinite(Number(sec)))return "";sec=Number(sec);return `${Math.floor(sec/60)}:${String(Math.floor(sec%60)).padStart(2,"0")}`}
function normalize(item){return {id:item.id||item.url||crypto.randomUUID(),title:item.title||"未命名视频",url:item.url||"",thumbnail:item.thumbnail||"",author:item.author||item.source||"视频来源",duration:item.duration||0,source:item.source||"视频"}}
function youtubeId(raw){try{const u=new URL(raw);if(u.hostname.endsWith("youtu.be"))return u.pathname.split("/").filter(Boolean)[0]||"";if(u.hostname.includes("youtube.com")){if(u.pathname==="/watch")return u.searchParams.get("v")||"";const m=u.pathname.match(/^\/(?:embed|shorts|live)\/([^/?]+)/);return m?.[1]||""}}catch{}return ""}
function render(items){grid.innerHTML="";if(!items.length){grid.innerHTML='<div class="empty-state">没有找到视频。试试其他关键词，或粘贴一个视频网址。</div>';return}
 items.forEach((raw)=>{const item=normalize(raw),card=document.createElement("article");card.className="video-card";
 const thumb=item.thumbnail?`<img loading="lazy" src="${esc(item.thumbnail)}" alt="">`:'<div class="thumb-placeholder">▶</div>';
 const isFav=favorites().some(x=>x.url===item.url);
 card.innerHTML=`<div class="thumb" role="button" tabindex="0" aria-label="播放 ${esc(item.title)}">${thumb}${item.duration?`<span class="duration">${formatDuration(item.duration)}</span>`:""}</div><div class="card-body"><div style="min-width:0;flex:1"><p class="card-title">${esc(item.title)}</p><div class="card-meta">${esc(item.author)}</div></div><div class="card-actions"><button class="icon-btn fav" title="收藏" aria-label="收藏">${isFav?"★":"☆"}</button></div></div>`;
 const play=()=>playItem(item);card.querySelector(".thumb").addEventListener("click",play);card.querySelector(".thumb").addEventListener("keydown",e=>{if(e.key==="Enter"||e.key===" "){e.preventDefault();play()}});
 card.querySelector(".fav").addEventListener("click",()=>toggleFavorite(item));grid.append(card);
 });}
function stopPlayers(){if(hls){hls.destroy();hls=null}video.pause();video.removeAttribute("src");video.load();iframe.src="about:blank";iframe.hidden=true;video.hidden=false}
function playItem(raw){const item=normalize(raw);if(!item.url){setStatus("该结果没有可直接播放的媒体地址。");return}
 stopPlayers();$("#nowTitle").textContent=item.title;$("#sourceLabel").textContent=item.source||"在线媒体";empty.classList.add("hidden");
 const yt=youtubeId(item.url);
 if(yt){video.hidden=true;iframe.hidden=false;iframe.src=`https://www.youtube-nocookie.com/embed/${encodeURIComponent(yt)}?autoplay=1&rel=0`;setStatus("正在通过 YouTube 官方嵌入播放器播放。第三方平台可能显示其自身广告。")}
 else {const url=item.url;if(/\.m3u8($|\?)/i.test(url)&&window.Hls&&Hls.isSupported()){hls=new Hls();hls.loadSource(url);hls.attachMedia(video);hls.on(Hls.Events.ERROR,(_,d)=>{if(d.fatal)setStatus("HLS 播放失败：可能是来源站限制或地址失效。")})}
 else if(video.canPlayType("application/vnd.apple.mpegurl")&&/\.m3u8($|\?)/i.test(url))video.src=url;else video.src=url;
 video.play().catch(()=>setStatus("视频已加载。请点击播放键；若仍无法播放，可能是来源站限制或跨域策略。"));}
 const hist=historyItems().filter(x=>x.url!==item.url);hist.unshift({...item,watchedAt:Date.now()});write("uvp-history",hist.slice(0,80));}
async function searchVideos(q){setStatus("正在检索公开视频…");$("#listTitle").textContent=`“${q}” 的搜索结果`;
 try{const r=await fetch(`/api/search?q=${encodeURIComponent(q)}`);const data=await r.json();if(!r.ok)throw new Error(data.error||"搜索服务暂不可用");results=(data.items||[]).map(normalize);render(results);setStatus(results.length?`找到 ${results.length} 个结果。点击封面即可播放。`:"没有找到结果。")}
 catch(e){results=[];render([]);setStatus(`搜索失败：${e.message}。也可以直接粘贴媒体网址播放。`)}}
async function openUrl(raw){let u;try{u=new URL(raw)}catch{setStatus("请输入完整、有效的网址（包含 https://）。");return}
 if(!["http:","https:"].includes(u.protocol)){setStatus("仅支持 HTTP/HTTPS 视频地址。");return}
 const yt=youtubeId(u.href);if(yt){const item=normalize({title:"YouTube 视频",url:u.href,source:"YouTube"});results=[item,...results.filter(x=>x.url!==item.url)];render(results);playItem(item);return}
 if(/\.(mp4|webm|ogg|m3u8)(\?|$)/i.test(u.pathname+u.search)){const item=normalize({title:decodeURIComponent(u.pathname.split("/").pop()||"在线视频"),url:u.href,source:u.hostname});results=[item,...results.filter(x=>x.url!==item.url)];render(results);playItem(item);return}
 setStatus("正在识别网页中的公开视频地址…");
 try{const r=await fetch(`/api/resolve?url=${encodeURIComponent(u.href)}`);const d=await r.json();if(!r.ok)throw new Error(d.error||"无法解析");const item=normalize(d.item);if(item.url){results=[item,...results.filter(x=>x.url!==item.url)];render(results);playItem(item);setStatus("已识别视频并开始加载。")}else throw new Error("网页中没有发现可直接播放的媒体文件。")}
 catch(e){setStatus(`无法提取此网页的视频：${e.message}。可尝试复制网页中的 MP4/M3U8 直链。`)}}
function toggleFavorite(item){const f=favorites(),exists=f.some(x=>x.url===item.url);write("uvp-favorites",exists?f.filter(x=>x.url!==item.url):[item,...f]);setStatus(exists?"已取消收藏。":"已加入收藏。");if(activeTab==="favorites")render(favorites());else render(activeTab==="history"?historyItems():results)}
$("#searchForm").addEventListener("submit",e=>{e.preventDefault();const q=$("#query").value.trim();if(q){activeTab="results";setTabs();searchVideos(q)}});
$("#urlForm").addEventListener("submit",e=>{e.preventDefault();const u=$("#videoUrl").value.trim();if(u)openUrl(u)});
function setTabs(){document.querySelectorAll(".tab").forEach(b=>b.classList.toggle("active",b.dataset.tab===activeTab))}
document.querySelectorAll(".tab").forEach(b=>b.addEventListener("click",()=>{activeTab=b.dataset.tab;setTabs();if(activeTab==="history"){$("#listTitle").textContent="最近观看";render(historyItems())}else if(activeTab==="favorites"){$("#listTitle").textContent="我的收藏";render(favorites())}else{$("#listTitle").textContent="搜索结果";render(results)}}));
video.addEventListener("loadedmetadata",()=>empty.classList.add("hidden"));video.addEventListener("error",()=>{if(video.currentSrc)setStatus("视频加载失败。请检查链接、格式、跨域策略或来源站访问权限。")});
render([]);
