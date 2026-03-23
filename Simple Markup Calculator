import React, { useState } from "react";
export default function MarkupCalculator() {
  const defaultTiers = [
    { min: 0.0, max: 0.49, multiplier: 6.0 },
    { min: 0.5, max: 0.99, multiplier: 5.75 },
    { min: 1.0, max: 1.49, multiplier: 5.5 },
    { min: 1.5, max: 1.99, multiplier: 5.25 },
    { min: 2.0, max: 2.49, multiplier: 5.0 },
    { min: 2.5, max: 2.99, multiplier: 4.75 },
    { min: 3.0, max: 3.99, multiplier: 4.5 },
    { min: 4.0, max: 4.99, multiplier: 4.375 },
    { min: 5.0, max: 5.99, multiplier: 4.25 },
    { min: 6.0, max: 6.99, multiplier: 4.125 },
    { min: 7.0, max: 7.99, multiplier: 4.0 },
    { min: 8.0, max: 8.99, multiplier: 3.75 },
    { min: 9.0, max: 9.99, multiplier: 3.625 },
    { min: 10.0, max: 19.99, multiplier: 3.5 },
    { min: 20.0, max: 29.99, multiplier: 3.375 },
    { min: 30.0, max: 39.99, multiplier: 3.25 },
    { min: 40.0, max: 49.99, multiplier: 3.125 },
    { min: 50.0, max: 59.99, multiplier: 3.0 },
    { min: 60.0, max: 69.99, multiplier: 2.75 },
    { min: 70.0, max: 79.99, multiplier: 2.625 },
    { min: 80.0, max: 89.99, multiplier: 2.5 },
    { min: 90.0, max: 99.99, multiplier: 2.3332 },
    { min: 100.0, max: 139.99, multiplier: 2.2499 },
    { min: 140.0, max: 169.99, multiplier: 2.1666 },
    { min: 170.0, max: 199.99, multiplier: 2.0 },
    { min: 200.0, max: 239.99, multiplier: 1.855 },
    { min: 240.0, max: 269.99, multiplier: 1.8225 },
    { min: 270.0, max: 299.99, multiplier: 1.7862 },
    { min: 300.0, max: 349.99, multiplier: 1.75 },
    { min: 350.0, max: 399.99, multiplier: 1.725 },
    { min: 400.0, max: 499.99, multiplier: 1.6875 },
    { min: 500.0, max: 749.99, multiplier: 1.6 },
    { min: 750.0, max: 999.99, multiplier: 1.55 },
    { min: 1000.0, max: 1499.99, multiplier: 1.5 },
    { min: 1500.0, max: 1999.99, multiplier: 1.45 },
    { min: 2000.0, max: 2999.99, multiplier: 1.4 },
    { min: 3000.0, max: 4999.99, multiplier: 1.35 },
    { min: 5000.0, max: 9999.99, multiplier: 1.3375 },
    { min: 10000.0, max: 24999.99, multiplier: 1.3333 },
    { min: 25000.0, max: 49999.0, multiplier: 1.33 },
  ];

  const [cost, setCost] = useState("");

  const parsedCost = parseFloat(cost) || 0;

  const activeTier = defaultTiers.find(
    (tier) => parsedCost >= tier.min && parsedCost <= tier.max
  );

  const multiplier = activeTier ? activeTier.multiplier : 0;
  const sellPrice = parsedCost * multiplier;

  return (
    <div className="min-h-screen flex items-center justify-center bg-slate-100 p-6">
      <div className="bg-white p-8 rounded-3xl shadow-lg w-full max-w-md text-center">
        <h1 className="text-2xl font-bold mb-4">Markup Calculator</h1>

        <input
          type="number"
          placeholder="Enter Cost"
          value={cost}
          onChange={(e) => setCost(e.target.value)}
          className="w-full p-3 border rounded-xl mb-4 text-lg"
        />

        <div className="space-y-2 text-left">
          <p>
            <strong>Multiplier:</strong> {multiplier}
          </p>
          <p>
            <strong>Sell Price:</strong> ${sellPrice.toFixed(2)}
          </p>
        </div>
      </div>
    </div>
  );
}
