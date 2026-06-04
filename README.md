const API_BASE = 'https://api.km.cocweb3.com/api';
const API_CODE = 'b3ac93fb93814b72a8ea57975e5113b1';
const INTERVAL_MS = 5 * 60 * 1000;

async function post(endpoint) {
  const res = await fetch(`${API_BASE}${endpoint}`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json', 'X-Api-Code': API_CODE },
    body: '{}',
  });
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  return res.json();
}

async function runCycle() {
  try {
    const stateData = await post('/checkMiningState');
    console.log(`state=${stateData.miningState}`);
    if (stateData.miningState === 0) {
      console.log('Starting...', JSON.stringify(await post('/startMining')));
    } else if (stateData.miningState === 2) {
      console.log('Ending...', JSON.stringify(await post('/endMining')));
    }
  } catch (err) { console.error('ERR:', err.message); }
}

console.log('Miner started');
runCycle();
setInterval(runCycle, INTERVAL_MS);
{ "name": "clawquest-miner", "version": "1.0.0", "main": "clawquest-miner.js", "scripts": { "start": "node clawquest-miner.js" } }
