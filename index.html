import React, { useState, useEffect } from 'react';
import { Coins, Users, Building2, Factory, Landmark, Crown, TrendingUp } from 'lucide-react';

export default function IdleGame() {
  const [gold, setGold] = useState(0);
  const [goldPerSecond, setGoldPerSecond] = useState(0);
  const [level, setLevel] = useState(1);
  const [xp, setXp] = useState(0);
  
  const [buildings, setBuildings] = useState({
    workers: { count: 0, cost: 10, production: 1, icon: Users },
    shops: { count: 0, cost: 100, production: 5, icon: Building2 },
    factories: { count: 0, cost: 1000, production: 25, icon: Factory },
    banks: { count: 0, cost: 10000, production: 100, icon: Landmark },
    palaces: { count: 0, cost: 100000, production: 500, icon: Crown }
  });

  const buildingNames = {
    workers: 'Ouvriers',
    shops: 'Boutiques',
    factories: 'Usines',
    banks: 'Banques',
    palaces: 'Palais'
  };

  // Production automatique
  useEffect(() => {
    const interval = setInterval(() => {
      const totalProduction = Object.values(buildings).reduce(
        (sum, building) => sum + (building.count * building.production), 0
      );
      setGoldPerSecond(totalProduction);
      setGold(prev => prev + totalProduction);
      setXp(prev => prev + totalProduction * 0.1);
    }, 1000);

    return () => clearInterval(interval);
  }, [buildings]);

  // Système de niveau
  useEffect(() => {
    const xpNeeded = level * 100;
    if (xp >= xpNeeded) {
      setLevel(prev => prev + 1);
      setXp(0);
      setGold(prev => prev + level * 50);
    }
  }, [xp, level]);

  const handleClick = () => {
    const clickPower = level;
    setGold(prev => prev + clickPower);
    setXp(prev => prev + 0.5);
  };

  const buyBuilding = (type) => {
    const building = buildings[type];
    if (gold >= building.cost) {
      setGold(prev => prev - building.cost);
      setBuildings(prev => ({
        ...prev,
        [type]: {
          ...prev[type],
          count: prev[type].count + 1,
          cost: Math.floor(prev[type].cost * 1.15)
        }
      }));
      setXp(prev => prev + 5);
    }
  };

  const formatNumber = (num) => {
    if (num >= 1000000) return (num / 1000000).toFixed(1) + 'M';
    if (num >= 1000) return (num / 1000).toFixed(1) + 'K';
    return Math.floor(num);
  };

  const xpNeeded = level * 100;
  const xpProgress = (xp / xpNeeded) * 100;

  return (
    <div className="min-h-screen bg-gradient-to-br from-amber-50 to-orange-100 p-4">
      <div className="max-w-4xl mx-auto">
        {/* En-tête */}
        <div className="bg-white rounded-lg shadow-lg p-6 mb-4">
          <h1 className="text-3xl font-bold text-amber-800 mb-4 flex items-center gap-2">
            <Crown className="text-yellow-500" />
            Empire Builder
          </h1>
          
          <div className="grid grid-cols-1 md:grid-cols-3 gap-4">
            <div className="bg-gradient-to-r from-yellow-100 to-yellow-200 p-4 rounded-lg">
              <div className="flex items-center gap-2 text-yellow-800 font-semibold mb-1">
                <Coins size={20} />
                Or
              </div>
              <div className="text-2xl font-bold text-yellow-900">{formatNumber(gold)}</div>
            </div>
            
            <div className="bg-gradient-to-r from-green-100 to-green-200 p-4 rounded-lg">
              <div className="flex items-center gap-2 text-green-800 font-semibold mb-1">
                <TrendingUp size={20} />
                Par seconde
              </div>
              <div className="text-2xl font-bold text-green-900">{formatNumber(goldPerSecond)}/s</div>
            </div>
            
            <div className="bg-gradient-to-r from-purple-100 to-purple-200 p-4 rounded-lg">
              <div className="flex items-center gap-2 text-purple-800 font-semibold mb-1">
                <Crown size={20} />
                Niveau {level}
              </div>
              <div className="w-full bg-purple-300 rounded-full h-2 mt-2">
                <div 
                  className="bg-purple-600 h-2 rounded-full transition-all duration-300"
                  style={{ width: `${xpProgress}%` }}
                ></div>
              </div>
            </div>
          </div>
        </div>

        {/* Zone de clic */}
        <div className="bg-white rounded-lg shadow-lg p-8 mb-4 text-center">
          <button
            onClick={handleClick}
            className="w-48 h-48 mx-auto bg-gradient-to-br from-yellow-400 to-orange-500 hover:from-yellow-500 hover:to-orange-600 rounded-full shadow-2xl transform hover:scale-105 active:scale-95 transition-all duration-150 flex items-center justify-center text-white font-bold text-xl"
          >
            <div>
              <Coins size={64} />
              <div className="mt-2">+{level} Or</div>
            </div>
          </button>
          <p className="text-gray-600 mt-4">Cliquez pour gagner de l'or !</p>
        </div>

        {/* Bâtiments */}
        <div className="bg-white rounded-lg shadow-lg p-6">
          <h2 className="text-2xl font-bold text-amber-800 mb-4">Bâtiments</h2>
          <div className="space-y-3">
            {Object.entries(buildings).map(([type, building]) => {
              const Icon = building.icon;
              const canBuy = gold >= building.cost;
              
              return (
                <div key={type} className="flex items-center justify-between p-4 bg-gray-50 rounded-lg hover:bg-gray-100 transition-colors">
                  <div className="flex items-center gap-3 flex-1">
                    <Icon size={32} className="text-amber-600" />
                    <div>
                      <div className="font-semibold text-gray-800">{buildingNames[type]}</div>
                      <div className="text-sm text-gray-600">
                        +{building.production} or/s · Possédés: {building.count}
                      </div>
                    </div>
                  </div>
                  <button
                    onClick={() => buyBuilding(type)}
                    disabled={!canBuy}
                    className={`px-6 py-2 rounded-lg font-semibold transition-all ${
                      canBuy
                        ? 'bg-amber-500 hover:bg-amber-600 text-white cursor-pointer'
                        : 'bg-gray-300 text-gray-500 cursor-not-allowed'
                    }`}
                  >
                    {formatNumber(building.cost)} <Coins size={16} className="inline" />
                  </button>
                </div>
              );
            })}
          </div>
        </div>

        {/* Stats totales */}
        <div className="bg-white rounded-lg shadow-lg p-6 mt-4">
          <h3 className="text-xl font-bold text-amber-800 mb-3">Statistiques</h3>
          <div className="grid grid-cols-2 md:grid-cols-4 gap-4 text-center">
            <div>
              <div className="text-2xl font-bold text-amber-600">
                {Object.values(buildings).reduce((sum, b) => sum + b.count, 0)}
              </div>
              <div className="text-sm text-gray-600">Bâtiments totaux</div>
            </div>
            <div>
              <div className="text-2xl font-bold text-green-600">{level}</div>
              <div className="text-sm text-gray-600">Niveau</div>
            </div>
            <div>
              <div className="text-2xl font-bold text-purple-600">{formatNumber(goldPerSecond)}</div>
              <div className="text-sm text-gray-600">Or par seconde</div>
            </div>
            <div>
              <div className="text-2xl font-bold text-blue-600">{formatNumber(gold)}</div>
              <div className="text-sm text-gray-600">Or total</div>
            </div>
          </div>
        </div>
      </div>
    </div>
  );
}
