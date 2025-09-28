const DOM = {
  search: document.getElementById('search'),
  searchBtn: document.getElementById('searchBtn'),
  coinInfo: document.getElementById('coinInfo'),
  coinName: document.getElementById('coinName'),
  price: document.getElementById('price'),
  change: document.getElementById('change'),
  marketcap: document.getElementById('marketcap'),
  popular: document.getElementById('popular'),
  spark: document.getElementById('spark'),
  darkToggle: document.getElementById('darkToggle'),
  intervalLabel: document.getElementById('interval')
}

const COINS = ['bitcoin','ethereum','tether','binancecoin','ripple','cardano','solana']
let refreshInterval = 30000 // 30s
let refreshTimer = null

async function fetchCoin(id){
  const res = await fetch(`/api/coin/${encodeURIComponent(id)}`)
  if(!res.ok) throw new Error('Coin not found')
  return await res.json()
}

async function fetchMarketChart(id, days=7){
  const res = await fetch(`/api/market_chart/${encodeURIComponent(id)}?days=${days}`)
  const json = await res.json()
  return json.prices.map(p=>p[1])
}

function renderSparkline(canvas, data){
  const ctx = canvas.getContext('2d')
  const w = canvas.width, h = canvas.height
  ctx.clearRect(0,0,w,h)
  if(!data || data.length===0) return
  const min = Math.min(...data), max = Math.max(...data)
  ctx.beginPath()
  data.forEach((v,i)=>{
    const x = (i/(data.length-1))*(w-8)+4
    const y = h - ((v-min)/(max-min||1))*(h-8)-4
    if(i===0) ctx.moveTo(x,y); else ctx.lineTo(x,y)
  })
  ctx.strokeStyle = getComputedStyle(document.body).getPropertyValue('--accent').trim() || '#0b84ff'
  ctx.lineWidth = 2
  ctx.stroke()
}

async function showCoin(id){
  try{
    DOM.coinInfo.classList.remove('hidden')
    DOM.coinName.textContent = 'Loading...'
    const info = await fetchCoin(id)
    const md = info.market_data
    DOM.coinName.textContent = `${info.name} (${info.symbol.toUpperCase()})`
    DOM.price.textContent = `$${md.current_price.usd.toLocaleString()}`
    const ch = md.price_change_percentage_24h.toFixed(2)
    DOM.change.textContent = `${ch}%`
    DOM.change.style.color = ch>=0 ? 'var(--accent)' : '#ff6b6b'
    DOM.marketcap.textContent = `$${md.market_cap.usd.toLocaleString()}`
    const prices = await fetchMarketChart(id, 7)
    renderSparkline(DOM.spark, prices)
  }catch(e){
    alert('Coin not found or server error')
  }
}

function setupPopular(){
  DOM.popular.innerHTML = ''
  COINS.forEach(c=>{
    const btn = document.createElement('button')
    btn.className = 'coin-pill'
    btn.textContent = c
    btn.onclick = ()=> showCoin(c)
    DOM.popular.appendChild(btn)
  })
}

DOM.searchBtn.addEventListener('click', ()=>{
  const q = DOM.search.value.trim().toLowerCase()
  if(q) showCoin(q)
})
DOM.search.addEventListener('keyup', (e)=>{ if(e.key==='Enter') DOM.searchBtn.click() })
DOM.darkToggle.addEventListener('change', (e)=> document.body.classList.toggle('dark', e.target.checked))

function startAutoRefresh(){
  if(refreshTimer) clearInterval(refreshTimer)
  refreshTimer = setInterval(()=>{
    const name = DOM.coinName.textContent.split(' ')[0].toLowerCase()
    if(name) showCoin(name)
  }, refreshInterval)
}

setupPopular()
showCoin('bitcoin')
startAutoRefresh()
DOM.intervalLabel.textContent = (refreshInterval/1000).toString()
