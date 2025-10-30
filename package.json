import React, { useState } from "react";

// QQ Monetary Drawdown Web Calculator (Enhanced)
// - Uses Excel formulas for Buy & Sell Positions
// - Includes image from first tab (Quantum Queen)
// - Grid Distance defaults to 2 for Buy, 3 for Sell

export default function QQMonetaryDrawdown() {
  const [tab, setTab] = useState("buy");
  const [accountBalance, setAccountBalance] = useState(5000);
  const [fixedLot, setFixedLot] = useState(0.01);
  const [entryPrice, setEntryPrice] = useState(4100);
  const [gridDistance, setGridDistance] = useState(2);
  const [steps, setSteps] = useState(10);

  // Automatically adjust grid distance default based on tab
  React.useEffect(() => {
    if (tab === "buy") setGridDistance(2);
    else if (tab === "sell") setGridDistance(3);
  }, [tab]);

  // Derived cells (Excel formulas)
  const G58 = fixedLot * 100;
  const G59 = G58 * gridDistance;

  const sign = tab === "buy" ? -1 : 1;
  const signPL = tab === "buy" ? -1 : 1;

  // Build rows for calculation
  const rows = [];
  let prevH = entryPrice;
  let prevI = 0;
  let cumF = 0;
  let cumJ = 0;

  for (let i = 1; i <= steps; i++) {
    const H = i === 1 ? entryPrice : prevH + sign * gridDistance;
    const F = (H / 500) * G58;
    const I = i === 1 ? 0 : prevI + signPL * G59;
    cumF += F;
    cumJ += I;

    rows.push({ step: i, investment: F, cumulativeInvestment: cumF, price: H, pl: I, cumulativePL: cumJ });

    prevH = H;
    prevI = I;
  }

  const totalInvestment = rows.length ? rows[rows.length - 1].cumulativeInvestment : 0;
  const totalCumulativePL = rows.length ? rows[rows.length - 1].cumulativePL : 0;
  const maxDrawdownValue = Math.min(...rows.map(r => r.cumulativePL));
  const drawdownPct = (Math.abs(maxDrawdownValue) / accountBalance) * 100;

  return (
    <div className="max-w-5xl mx-auto p-6 bg-gray-50 min-h-screen">
      <div className="flex flex-col items-center mb-6">
        <img src="/quantum-queen-logo.png" alt="Quantum Queen Logo" className="w-48 h-auto mb-3 rounded-xl shadow-lg" />
        <h1 className="text-3xl font-bold text-gray-800 mb-2">QQ Monetary Drawdown Calculator</h1>
        <p className="text-gray-600 text-center max-w-xl">This tool replicates the Excel formulas from the Quantum Queen Monetary Drawdown model for Buy and Sell Positions. Adjust the inputs and see how grid spacing and lot sizes affect drawdown.</p>
      </div>

      <div className="mb-6 flex justify-center gap-4">
        <button
          className={`px-6 py-2 rounded-lg shadow-md ${tab === "buy" ? "bg-sky-600 text-white" : "bg-gray-200 text-gray-700"}`}
          onClick={() => setTab("buy")}
        >
          Buy Positions
        </button>
        <button
          className={`px-6 py-2 rounded-lg shadow-md ${tab === "sell" ? "bg-sky-600 text-white" : "bg-gray-200 text-gray-700"}`}
          onClick={() => setTab("sell")}
        >
          Sell Positions
        </button>
      </div>

      <div className="grid grid-cols-1 md:grid-cols-2 gap-4 mb-6">
        <div className="p-4 bg-white border rounded-xl shadow-sm">
          <label className="block text-sm font-medium">Account Balance (Acc.BALANCE)</label>
          <input type="number" value={accountBalance} onChange={e => setAccountBalance(Number(e.target.value))} className="mt-1 w-full p-2 rounded border" />

          <label className="block text-sm font-medium mt-3">Fixed Lot Size (FIXED LOT SIZE)</label>
          <input type="number" step="0.0001" value={fixedLot} onChange={e => setFixedLot(Number(e.target.value))} className="mt-1 w-full p-2 rounded border" />

          <label className="block text-sm font-medium mt-3">Gold Price (ENTRY PRICE)</label>
          <input type="number" value={entryPrice} onChange={e => setEntryPrice(Number(e.target.value))} className="mt-1 w-full p-2 rounded border" />
        </div>

        <div className="p-4 bg-white border rounded-xl shadow-sm">
          <label className="block text-sm font-medium">Grid Distance (GRID DISTANCE)</label>
          <input type="number" value={gridDistance} onChange={e => setGridDistance(Number(e.target.value))} className="mt-1 w-full p-2 rounded border" />

          <label className="block text-sm font-medium mt-3">Number of Steps</label>
          <input type="number" min={1} value={steps} onChange={e => setSteps(Number(e.target.value))} className="mt-1 w-full p-2 rounded border" />

          <div className="mt-4 text-sm bg-gray-100 p-2 rounded">
            <div>G58 = FIXED LOT * 100 = <strong>{G58}</strong></div>
            <div>G59 = G58 * GRID DISTANCE = <strong>{G59}</strong></div>
          </div>
        </div>
      </div>

      <div className="mb-6">
        <h2 className="text-lg font-semibold mb-2">Summary</h2>
        <div className="grid grid-cols-1 md:grid-cols-4 gap-3">
          <div className="p-3 border rounded bg-white shadow-sm">
            <div className="text-xs text-gray-500">Total Investment</div>
            <div className="text-xl font-bold">{totalInvestment.toFixed(2)}</div>
          </div>
          <div className="p-3 border rounded bg-white shadow-sm">
            <div className="text-xs text-gray-500">Total Cumulative P&L</div>
            <div className="text-xl font-bold">{totalCumulativePL.toFixed(2)}</div>
          </div>
          <div className="p-3 border rounded bg-white shadow-sm">
            <div className="text-xs text-gray-500">Max Drawdown (value)</div>
            <div className="text-xl font-bold">{maxDrawdownValue.toFixed(2)}</div>
          </div>
          <div className="p-3 border rounded bg-white shadow-sm">
            <div className="text-xs text-gray-500">Max Drawdown (% of Balance)</div>
            <div className="text-xl font-bold">{drawdownPct.toFixed(2)}%</div>
          </div>
        </div>
      </div>

      <div className="overflow-x-auto">
        <table className="min-w-full border-collapse bg-white rounded-xl shadow-sm">
          <thead>
            <tr className="text-left bg-gray-100">
              <th className="p-2 border">Step</th>
              <th className="p-2 border">Investment (F)</th>
              <th className="p-2 border">Cumulative Investment (G)</th>
              <th className="p-2 border">Price (H)</th>
              <th className="p-2 border">P&L (I)</th>
              <th className="p-2 border">Cumulative P&L (J)</th>
            </tr>
          </thead>
          <tbody>
            {rows.map(r => (
              <tr key={r.step} className="odd:bg-white even:bg-gray-50">
                <td className="p-2 border">{r.step}</td>
                <td className="p-2 border">{r.investment.toFixed(2)}</td>
                <td className="p-2 border">{r.cumulativeInvestment.toFixed(2)}</td>
                <td className="p-2 border">{r.price.toFixed(4)}</td>
                <td className="p-2 border">{r.pl.toFixed(2)}</td>
                <td className="p-2 border">{r.cumulativePL.toFixed(2)}</td>
              </tr>
            ))}
          </tbody>
        </table>
      </div>

      <div className="mt-6 text-sm text-gray-600 text-center">
        <p>© Quantum Queen — Monetary Drawdown Calculator. Excel-accurate web conversion.</p>
      </div>
    </div>
  );
}
