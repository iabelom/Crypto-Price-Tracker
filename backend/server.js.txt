const express = require('express')
const fetch = require('node-fetch')
const path = require('path')
const cors = require('cors')

const app = express()
const PORT = process.env.PORT || 3000

app.use(cors())
app.use(express.json())

// Serve frontend static files
app.use('/', express.static(path.join(__dirname, '..', 'frontend')))

// Proxy coin info
app.get('/api/coin/:id', async (req, res) => {
  const id = req.params.id
  try {
    const r = await fetch(`https://api.coingecko.com/api/v3/coins/${encodeURIComponent(id)}?localization=false&market_data=true`)
    if(!r.ok) return res.status(r.status).send({ error: 'Upstream error' })
    const j = await r.json()
    res.json(j)
  } catch (err) {
    console.error(err)
    res.status(500).json({ error: 'Server error' })
  }
})

// Proxy market chart
app.get('/api/market_chart/:id', async (req, res) => {
  const id = req.params.id
  const days = req.query.days || '7'
  try {
    const r = await fetch(`https://api.coingecko.com/api/v3/coins/${encodeURIComponent(id)}/market_chart?vs_currency=usd&days=${encodeURIComponent(days)}`)
    if(!r.ok) return res.status(r.status).send({ error: 'Upstream error' })
    const j = await r.json()
    res.json(j)
  } catch (err) {
    console.error(err)
    res.status(500).json({ error: 'Server error' })
  }
})

// fallback for any other route to frontend
app.get('*', (req,res)=> {
  res.sendFile(path.join(__dirname,'..','frontend','index.html'))
})

app.listen(PORT, ()=> console.log(`Server running on http://localhost:${PORT}`))
