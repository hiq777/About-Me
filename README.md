<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1000 200" width="1000" height="200">
  <defs>
    <linearGradient id="bg" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%" stop-color="#071018" />
      <stop offset="50%" stop-color="#0d1b2a" />
      <stop offset="100%" stop-color="#06090f" />
    </linearGradient>

    <filter id="neon-glow" x="-30%" y="-30%" width="160%" height="160%">
      <feGaussianBlur stdDeviation="5" result="blur1" />
      <feGaussianBlur stdDeviation="12" result="blur2" />
      <feMerge>
        <feMergeNode in="blur2" />
        <feMergeNode in="blur1" />
        <feMergeNode in="SourceGraphic" />
      </feMerge>
    </filter>
  </defs>

  <rect width="1000" height="200" fill="url(#bg)" rx="15" ry="15" />
  <rect x="0" y="195" width="1000" height="5" fill="#0fb7d4" />

  <rect x="50" y="90" width="10" height="20" rx="2" fill="#2a2a2a" />
  <rect x="70" y="90" width="10" height="20" rx="2" fill="#0fb7d4" opacity="0.6" />
  <rect x="920" y="90" width="10" height="20" rx="2" fill="#0fb7d4" opacity="0.6" />
  <rect x="940" y="90" width="10" height="20" rx="2" fill="#2a2a2a" />

  <text x="500" y="112" dominant-baseline="middle" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-weight="bold" font-size="90" letter-spacing="6" fill="#0fb7d4" filter="url(#neon-glow)">
    HiQ
  </text>
</svg>
