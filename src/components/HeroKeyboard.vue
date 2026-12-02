<template>
  <div class="relative w-full h-full flex items-center justify-center select-none pointer-events-none">
    <svg
      viewBox="50 0 620 580"
      class="w-full h-auto max-w-212.5 lg:max-w-276.25 drop-shadow-sm will-change-transform"
      fill="none"
      xmlns="http://www.w3.org/2000/svg"
      role="img"
      aria-label="Monochromatic mechanical keyboard assembly with left-to-right wave and crimson ESC key"
    >
      <defs>
        <filter id="ambientShadow" x="-20%" y="-20%" width="140%" height="140%">
          <feGaussianBlur stdDeviation="8" />
        </filter>
        <filter id="layerShadow" x="-20%" y="-20%" width="140%" height="140%">
          <feDropShadow dx="0" dy="6" stdDeviation="5" flood-color="#000000" flood-opacity="0.10" />
        </filter>
      </defs>

      <!-- 1. CHASSIS / CASE LAYER -->
      <g
        id="layer-case"
        :style="caseStyle"
        class="transition-transform duration-75"
      >
      <polygon points="230,201 645.69,441 487.21,532.5 71.52,292.5" fill="#1C1B1A" opacity="0.12" filter="url(#ambientShadow)" />
      <polygon points="628.37,429 628.37,411 487.21,492.5 487.21,510.5" fill="#CAC8C4" stroke="#B8B6B2" stroke-width="0.4" />
      <polygon points="88.84,280.5 88.84,262.5 487.21,492.5 487.21,510.5" fill="#B5B3AF" stroke="#A6A4A0" stroke-width="0.4" />
      <polygon points="230,181 628.37,411 487.21,492.5 88.84,262.5" fill="#E5E4E0" stroke="#CBC9C5" stroke-width="0.4" />
      <polygon points="230,199 607.59,417 487.21,486.5 109.62,268.5" fill="#72706E" />
      <polygon points="418.79,294 439.58,306 439.58,312 418.79,300" fill="#2B2A29" />
      </g>

      <!-- 2. PCB LAYER -->
      <g
        id="layer-pcb"
        :style="pcbStyle"
        filter="url(#layerShadow)"
        class="transition-transform duration-75"
      >
      <polygon points="607.59,411 607.59,409 487.21,478.5 487.21,480.5" fill="#949290" />
      <polygon points="109.62,262.5 109.62,260.5 487.21,478.5 487.21,480.5" fill="#83817F" />
      <polygon points="230,191 607.59,409 487.21,478.5 109.62,260.5" fill="#E8E6E2" stroke="#B8B6B2" stroke-width="0.4" />
      <circle cx="229.13" cy="204" r="1.3" fill="#C5A059" />
      <circle cx="230.87" cy="209" r="1.3" fill="#C5A059" />
      <circle cx="252.52" cy="217.5" r="1.3" fill="#C5A059" />
      <circle cx="254.25" cy="222.5" r="1.3" fill="#C5A059" />
      <circle cx="275.9" cy="231" r="1.3" fill="#C5A059" />
      <circle cx="277.63" cy="236" r="1.3" fill="#C5A059" />
      <circle cx="299.28" cy="244.5" r="1.3" fill="#C5A059" />
      <circle cx="301.01" cy="249.5" r="1.3" fill="#C5A059" />
      <circle cx="322.66" cy="258" r="1.3" fill="#C5A059" />
      <circle cx="324.4" cy="263" r="1.3" fill="#C5A059" />
      <circle cx="346.05" cy="271.5" r="1.3" fill="#C5A059" />
      <circle cx="347.78" cy="276.5" r="1.3" fill="#C5A059" />
      <circle cx="369.43" cy="285" r="1.3" fill="#C5A059" />
      <circle cx="371.16" cy="290" r="1.3" fill="#C5A059" />
      <circle cx="392.81" cy="298.5" r="1.3" fill="#C5A059" />
      <circle cx="394.54" cy="303.5" r="1.3" fill="#C5A059" />
      <circle cx="416.2" cy="312" r="1.3" fill="#C5A059" />
      <circle cx="417.93" cy="317" r="1.3" fill="#C5A059" />
      <circle cx="439.58" cy="325.5" r="1.3" fill="#C5A059" />
      <circle cx="441.31" cy="330.5" r="1.3" fill="#C5A059" />
      <circle cx="462.96" cy="339" r="1.3" fill="#C5A059" />
      <circle cx="464.69" cy="344" r="1.3" fill="#C5A059" />
      <circle cx="486.34" cy="352.5" r="1.3" fill="#C5A059" />
      <circle cx="488.08" cy="357.5" r="1.3" fill="#C5A059" />
      <circle cx="509.73" cy="366" r="1.3" fill="#C5A059" />
      <circle cx="511.46" cy="371" r="1.3" fill="#C5A059" />
      <circle cx="544.8" cy="386.25" r="1.3" fill="#C5A059" />
      <circle cx="546.53" cy="391.25" r="1.3" fill="#C5A059" />
      <circle cx="579.87" cy="406.5" r="1.3" fill="#C5A059" />
      <circle cx="581.61" cy="411.5" r="1.3" fill="#C5A059" />
      <line x1="226.97" y1="204.75" x2="583.77" y2="410.75" stroke="#C5A059" stroke-width="0.5" stroke-dasharray="8 4" opacity="0.65" />
      <circle cx="211.6" cy="220.88" r="1.3" fill="#C5A059" />
      <circle cx="213.33" cy="225.88" r="1.3" fill="#C5A059" />
      <circle cx="240.83" cy="237.75" r="1.3" fill="#C5A059" />
      <circle cx="242.56" cy="242.75" r="1.3" fill="#C5A059" />
      <circle cx="264.21" cy="251.25" r="1.3" fill="#C5A059" />
      <circle cx="265.94" cy="256.25" r="1.3" fill="#C5A059" />
      <circle cx="287.59" cy="264.75" r="1.3" fill="#C5A059" />
      <circle cx="289.32" cy="269.75" r="1.3" fill="#C5A059" />
      <circle cx="310.97" cy="278.25" r="1.3" fill="#C5A059" />
      <circle cx="312.71" cy="283.25" r="1.3" fill="#C5A059" />
      <circle cx="334.36" cy="291.75" r="1.3" fill="#C5A059" />
      <circle cx="336.09" cy="296.75" r="1.3" fill="#C5A059" />
      <circle cx="357.74" cy="305.25" r="1.3" fill="#C5A059" />
      <circle cx="359.47" cy="310.25" r="1.3" fill="#C5A059" />
      <circle cx="381.12" cy="318.75" r="1.3" fill="#C5A059" />
      <circle cx="382.85" cy="323.75" r="1.3" fill="#C5A059" />
      <circle cx="404.5" cy="332.25" r="1.3" fill="#C5A059" />
      <circle cx="406.24" cy="337.25" r="1.3" fill="#C5A059" />
      <circle cx="427.89" cy="345.75" r="1.3" fill="#C5A059" />
      <circle cx="429.62" cy="350.75" r="1.3" fill="#C5A059" />
      <circle cx="451.27" cy="359.25" r="1.3" fill="#C5A059" />
      <circle cx="453" cy="364.25" r="1.3" fill="#C5A059" />
      <circle cx="474.65" cy="372.75" r="1.3" fill="#C5A059" />
      <circle cx="476.38" cy="377.75" r="1.3" fill="#C5A059" />
      <circle cx="498.03" cy="386.25" r="1.3" fill="#C5A059" />
      <circle cx="499.77" cy="391.25" r="1.3" fill="#C5A059" />
      <circle cx="527.26" cy="403.13" r="1.3" fill="#C5A059" />
      <circle cx="529" cy="408.13" r="1.3" fill="#C5A059" />
      <circle cx="556.49" cy="420" r="1.3" fill="#C5A059" />
      <circle cx="558.22" cy="425" r="1.3" fill="#C5A059" />
      <line x1="203.59" y1="218.25" x2="560.39" y2="424.25" stroke="#C5A059" stroke-width="0.5" stroke-dasharray="8 4" opacity="0.65" />
      <circle cx="191.14" cy="236.06" r="1.3" fill="#C5A059" />
      <circle cx="192.87" cy="241.06" r="1.3" fill="#C5A059" />
      <circle cx="223.29" cy="254.63" r="1.3" fill="#C5A059" />
      <circle cx="225.02" cy="259.63" r="1.3" fill="#C5A059" />
      <circle cx="246.67" cy="268.13" r="1.3" fill="#C5A059" />
      <circle cx="248.4" cy="273.13" r="1.3" fill="#C5A059" />
      <circle cx="270.05" cy="281.63" r="1.3" fill="#C5A059" />
      <circle cx="271.79" cy="286.63" r="1.3" fill="#C5A059" />
      <circle cx="293.44" cy="295.13" r="1.3" fill="#C5A059" />
      <circle cx="295.17" cy="300.13" r="1.3" fill="#C5A059" />
      <circle cx="316.82" cy="308.63" r="1.3" fill="#C5A059" />
      <circle cx="318.55" cy="313.63" r="1.3" fill="#C5A059" />
      <circle cx="340.2" cy="322.13" r="1.3" fill="#C5A059" />
      <circle cx="341.93" cy="327.13" r="1.3" fill="#C5A059" />
      <circle cx="363.58" cy="335.63" r="1.3" fill="#C5A059" />
      <circle cx="365.32" cy="340.63" r="1.3" fill="#C5A059" />
      <circle cx="386.97" cy="349.13" r="1.3" fill="#C5A059" />
      <circle cx="388.7" cy="354.13" r="1.3" fill="#C5A059" />
      <circle cx="410.35" cy="362.63" r="1.3" fill="#C5A059" />
      <circle cx="412.08" cy="367.63" r="1.3" fill="#C5A059" />
      <circle cx="433.73" cy="376.13" r="1.3" fill="#C5A059" />
      <circle cx="435.46" cy="381.13" r="1.3" fill="#C5A059" />
      <circle cx="457.12" cy="389.63" r="1.3" fill="#C5A059" />
      <circle cx="458.85" cy="394.63" r="1.3" fill="#C5A059" />
      <circle cx="495.11" cy="411.56" r="1.3" fill="#C5A059" />
      <circle cx="496.84" cy="416.56" r="1.3" fill="#C5A059" />
      <circle cx="533.11" cy="433.5" r="1.3" fill="#C5A059" />
      <circle cx="534.84" cy="438.5" r="1.3" fill="#C5A059" />
      <line x1="180.2" y1="231.75" x2="537.01" y2="437.75" stroke="#C5A059" stroke-width="0.5" stroke-dasharray="8 4" opacity="0.65" />
      <circle cx="173.6" cy="252.94" r="1.3" fill="#C5A059" />
      <circle cx="175.33" cy="257.94" r="1.3" fill="#C5A059" />
      <circle cx="211.6" cy="274.88" r="1.3" fill="#C5A059" />
      <circle cx="213.33" cy="279.88" r="1.3" fill="#C5A059" />
      <circle cx="234.98" cy="288.38" r="1.3" fill="#C5A059" />
      <circle cx="236.71" cy="293.38" r="1.3" fill="#C5A059" />
      <circle cx="258.36" cy="301.88" r="1.3" fill="#C5A059" />
      <circle cx="260.09" cy="306.88" r="1.3" fill="#C5A059" />
      <circle cx="281.74" cy="315.38" r="1.3" fill="#C5A059" />
      <circle cx="283.48" cy="320.38" r="1.3" fill="#C5A059" />
      <circle cx="305.13" cy="328.88" r="1.3" fill="#C5A059" />
      <circle cx="306.86" cy="333.88" r="1.3" fill="#C5A059" />
      <circle cx="328.51" cy="342.38" r="1.3" fill="#C5A059" />
      <circle cx="330.24" cy="347.38" r="1.3" fill="#C5A059" />
      <circle cx="351.89" cy="355.88" r="1.3" fill="#C5A059" />
      <circle cx="353.63" cy="360.88" r="1.3" fill="#C5A059" />
      <circle cx="375.28" cy="369.38" r="1.3" fill="#C5A059" />
      <circle cx="377.01" cy="374.38" r="1.3" fill="#C5A059" />
      <circle cx="398.66" cy="382.88" r="1.3" fill="#C5A059" />
      <circle cx="400.39" cy="387.88" r="1.3" fill="#C5A059" />
      <circle cx="422.04" cy="396.38" r="1.3" fill="#C5A059" />
      <circle cx="423.77" cy="401.38" r="1.3" fill="#C5A059" />
      <circle cx="454.19" cy="414.94" r="1.3" fill="#C5A059" />
      <circle cx="455.92" cy="419.94" r="1.3" fill="#C5A059" />
      <circle cx="486.34" cy="433.5" r="1.3" fill="#C5A059" />
      <circle cx="488.08" cy="438.5" r="1.3" fill="#C5A059" />
      <circle cx="509.73" cy="447" r="1.3" fill="#C5A059" />
      <circle cx="511.46" cy="452" r="1.3" fill="#C5A059" />
      <line x1="156.82" y1="245.25" x2="513.62" y2="451.25" stroke="#C5A059" stroke-width="0.5" stroke-dasharray="8 4" opacity="0.65" />
      <circle cx="138.53" cy="259.69" r="1.3" fill="#C5A059" />
      <circle cx="140.26" cy="264.69" r="1.3" fill="#C5A059" />
      <circle cx="167.75" cy="276.56" r="1.3" fill="#C5A059" />
      <circle cx="169.49" cy="281.56" r="1.3" fill="#C5A059" />
      <circle cx="196.98" cy="293.44" r="1.3" fill="#C5A059" />
      <circle cx="198.71" cy="298.44" r="1.3" fill="#C5A059" />
      <circle cx="284.67" cy="344.06" r="1.3" fill="#C5A059" />
      <circle cx="286.4" cy="349.06" r="1.3" fill="#C5A059" />
      <circle cx="369.43" cy="393" r="1.3" fill="#C5A059" />
      <circle cx="371.16" cy="398" r="1.3" fill="#C5A059" />
      <circle cx="392.81" cy="406.5" r="1.3" fill="#C5A059" />
      <circle cx="394.54" cy="411.5" r="1.3" fill="#C5A059" />
      <circle cx="416.2" cy="420" r="1.3" fill="#C5A059" />
      <circle cx="417.93" cy="425" r="1.3" fill="#C5A059" />
      <circle cx="439.58" cy="433.5" r="1.3" fill="#C5A059" />
      <circle cx="441.31" cy="438.5" r="1.3" fill="#C5A059" />
      <circle cx="462.96" cy="447" r="1.3" fill="#C5A059" />
      <circle cx="464.69" cy="452" r="1.3" fill="#C5A059" />
      <circle cx="486.34" cy="460.5" r="1.3" fill="#C5A059" />
      <circle cx="488.08" cy="465.5" r="1.3" fill="#C5A059" />
      <line x1="133.44" y1="258.75" x2="490.24" y2="464.75" stroke="#C5A059" stroke-width="0.5" stroke-dasharray="8 4" opacity="0.65" />
      <polygon points="563.42,397.5 580.74,407.5 565.15,416.5 547.83,406.5" fill="#3D3C3A" />
      </g>

      <!-- 3. SWITCH PLATE LAYER -->
      <g
        id="layer-plate"
        :style="plateStyle"
        filter="url(#layerShadow)"
        class="transition-transform duration-75"
      >
      <polygon points="611.05,411 611.05,408 487.21,479.5 487.21,482.5" fill="#B3B2B0" />
      <polygon points="106.16,262.5 106.16,259.5 487.21,479.5 487.21,482.5" fill="#A2A09E" />
      <polygon points="230,188 611.05,408 487.21,479.5 106.16,259.5" fill="#DFDDD9" stroke="#9C9A98" stroke-width="0.4" />
      <polygon points="230,198.5 242.12,205.5 230,212.5 217.88,205.5" fill="#848380" stroke="#686765" stroke-width="0.25" />
      <polygon points="253.38,212 265.51,219 253.38,226 241.26,219" fill="#848380" stroke="#686765" stroke-width="0.25" />
      <polygon points="276.77,225.5 288.89,232.5 276.77,239.5 264.64,232.5" fill="#848380" stroke="#686765" stroke-width="0.25" />
      <polygon points="300.15,239 312.27,246 300.15,253 288.02,246" fill="#848380" stroke="#686765" stroke-width="0.25" />
      <polygon points="323.53,252.5 335.66,259.5 323.53,266.5 311.41,259.5" fill="#848380" stroke="#686765" stroke-width="0.25" />
      <polygon points="346.91,266 359.04,273 346.91,280 334.79,273" fill="#848380" stroke="#686765" stroke-width="0.25" />
      <polygon points="370.3,279.5 382.42,286.5 370.3,293.5 358.17,286.5" fill="#848380" stroke="#686765" stroke-width="0.25" />
      <polygon points="393.68,293 405.8,300 393.68,307 381.55,300" fill="#848380" stroke="#686765" stroke-width="0.25" />
      <polygon points="417.06,306.5 429.19,313.5 417.06,320.5 404.94,313.5" fill="#848380" stroke="#686765" stroke-width="0.25" />
      <polygon points="440.44,320 452.57,327 440.44,334 428.32,327" fill="#848380" stroke="#686765" stroke-width="0.25" />
      <polygon points="463.83,333.5 475.95,340.5 463.83,347.5 451.7,340.5" fill="#848380" stroke="#686765" stroke-width="0.25" />
      <polygon points="487.21,347 499.33,354 487.21,361 475.09,354" fill="#848380" stroke="#686765" stroke-width="0.25" />
      <polygon points="510.59,360.5 522.72,367.5 510.59,374.5 498.47,367.5" fill="#848380" stroke="#686765" stroke-width="0.25" />
      <polygon points="545.67,380.75 557.79,387.75 545.67,394.75 533.54,387.75" fill="#848380" stroke="#686765" stroke-width="0.25" />
      <polygon points="580.74,401 592.86,408 580.74,415 568.62,408" fill="#848380" stroke="#686765" stroke-width="0.25" />
      <polygon points="212.46,215.38 224.59,222.38 212.46,229.38 200.34,222.38" fill="#848380" stroke="#686765" stroke-width="0.25" />
      <polygon points="241.69,232.25 253.82,239.25 241.69,246.25 229.57,239.25" fill="#848380" stroke="#686765" stroke-width="0.25" />
      <polygon points="265.07,245.75 277.2,252.75 265.07,259.75 252.95,252.75" fill="#848380" stroke="#686765" stroke-width="0.25" />
      <polygon points="288.46,259.25 300.58,266.25 288.46,273.25 276.33,266.25" fill="#848380" stroke="#686765" stroke-width="0.25" />
      <polygon points="311.84,272.75 323.96,279.75 311.84,286.75 299.72,279.75" fill="#848380" stroke="#686765" stroke-width="0.25" />
      <polygon points="335.22,286.25 347.35,293.25 335.22,300.25 323.1,293.25" fill="#848380" stroke="#686765" stroke-width="0.25" />
      <polygon points="358.6,299.75 370.73,306.75 358.6,313.75 346.48,306.75" fill="#848380" stroke="#686765" stroke-width="0.25" />
      <polygon points="381.99,313.25 394.11,320.25 381.99,327.25 369.86,320.25" fill="#848380" stroke="#686765" stroke-width="0.25" />
      <polygon points="405.37,326.75 417.49,333.75 405.37,340.75 393.25,333.75" fill="#848380" stroke="#686765" stroke-width="0.25" />
      <polygon points="428.75,340.25 440.88,347.25 428.75,354.25 416.63,347.25" fill="#848380" stroke="#686765" stroke-width="0.25" />
      <polygon points="452.14,353.75 464.26,360.75 452.14,367.75 440.01,360.75" fill="#848380" stroke="#686765" stroke-width="0.25" />
      <polygon points="475.52,367.25 487.64,374.25 475.52,381.25 463.39,374.25" fill="#848380" stroke="#686765" stroke-width="0.25" />
      <polygon points="498.9,380.75 511.03,387.75 498.9,394.75 486.78,387.75" fill="#848380" stroke="#686765" stroke-width="0.25" />
      <polygon points="528.13,397.63 540.25,404.63 528.13,411.63 516,404.63" fill="#848380" stroke="#686765" stroke-width="0.25" />
      <polygon points="557.36,414.5 569.48,421.5 557.36,428.5 545.23,421.5" fill="#848380" stroke="#686765" stroke-width="0.25" />
      <polygon points="192,230.56 204.13,237.56 192,244.56 179.88,237.56" fill="#848380" stroke="#686765" stroke-width="0.25" />
      <polygon points="224.15,249.13 236.28,256.13 224.15,263.13 212.03,256.13" fill="#848380" stroke="#686765" stroke-width="0.25" />
      <polygon points="247.54,262.63 259.66,269.63 247.54,276.63 235.41,269.63" fill="#848380" stroke="#686765" stroke-width="0.25" />
      <polygon points="270.92,276.13 283.04,283.13 270.92,290.13 258.8,283.13" fill="#848380" stroke="#686765" stroke-width="0.25" />
      <polygon points="294.3,289.63 306.43,296.63 294.3,303.63 282.18,296.63" fill="#848380" stroke="#686765" stroke-width="0.25" />
      <polygon points="317.69,303.13 329.81,310.13 317.69,317.13 305.56,310.13" fill="#848380" stroke="#686765" stroke-width="0.25" />
      <polygon points="341.07,316.63 353.19,323.63 341.07,330.63 328.94,323.63" fill="#848380" stroke="#686765" stroke-width="0.25" />
      <polygon points="364.45,330.13 376.57,337.13 364.45,344.13 352.33,337.13" fill="#848380" stroke="#686765" stroke-width="0.25" />
      <polygon points="387.83,343.63 399.96,350.63 387.83,357.63 375.71,350.63" fill="#848380" stroke="#686765" stroke-width="0.25" />
      <polygon points="411.22,357.13 423.34,364.13 411.22,371.13 399.09,364.13" fill="#848380" stroke="#686765" stroke-width="0.25" />
      <polygon points="434.6,370.63 446.72,377.63 434.6,384.63 422.47,377.63" fill="#848380" stroke="#686765" stroke-width="0.25" />
      <polygon points="457.98,384.13 470.11,391.13 457.98,398.13 445.86,391.13" fill="#848380" stroke="#686765" stroke-width="0.25" />
      <polygon points="495.98,406.06 508.1,413.06 495.98,420.06 483.85,413.06" fill="#848380" stroke="#686765" stroke-width="0.25" />
      <polygon points="533.97,428 546.1,435 533.97,442 521.85,435" fill="#848380" stroke="#686765" stroke-width="0.25" />
      <polygon points="174.47,247.44 186.59,254.44 174.47,261.44 162.34,254.44" fill="#848380" stroke="#686765" stroke-width="0.25" />
      <polygon points="212.46,269.38 224.59,276.38 212.46,283.38 200.34,276.38" fill="#848380" stroke="#686765" stroke-width="0.25" />
      <polygon points="235.85,282.88 247.97,289.88 235.85,296.88 223.72,289.88" fill="#848380" stroke="#686765" stroke-width="0.25" />
      <polygon points="259.23,296.38 271.35,303.38 259.23,310.38 247.1,303.38" fill="#848380" stroke="#686765" stroke-width="0.25" />
      <polygon points="282.61,309.88 294.74,316.88 282.61,323.88 270.49,316.88" fill="#848380" stroke="#686765" stroke-width="0.25" />
      <polygon points="305.99,323.38 318.12,330.38 305.99,337.38 293.87,330.38" fill="#848380" stroke="#686765" stroke-width="0.25" />
      <polygon points="329.38,336.88 341.5,343.88 329.38,350.88 317.25,343.88" fill="#848380" stroke="#686765" stroke-width="0.25" />
      <polygon points="352.76,350.38 364.88,357.38 352.76,364.38 340.63,357.38" fill="#848380" stroke="#686765" stroke-width="0.25" />
      <polygon points="376.14,363.88 388.27,370.88 376.14,377.88 364.02,370.88" fill="#848380" stroke="#686765" stroke-width="0.25" />
      <polygon points="399.52,377.38 411.65,384.38 399.52,391.38 387.4,384.38" fill="#848380" stroke="#686765" stroke-width="0.25" />
      <polygon points="422.91,390.88 435.03,397.88 422.91,404.88 410.78,397.88" fill="#848380" stroke="#686765" stroke-width="0.25" />
      <polygon points="455.06,409.44 467.18,416.44 455.06,423.44 442.93,416.44" fill="#848380" stroke="#686765" stroke-width="0.25" />
      <polygon points="487.21,428 499.33,435 487.21,442 475.09,435" fill="#848380" stroke="#686765" stroke-width="0.25" />
      <polygon points="510.59,441.5 522.72,448.5 510.59,455.5 498.47,448.5" fill="#848380" stroke="#686765" stroke-width="0.25" />
      <polygon points="139.39,254.19 151.52,261.19 139.39,268.19 127.27,261.19" fill="#848380" stroke="#686765" stroke-width="0.25" />
      <polygon points="168.62,271.06 180.74,278.06 168.62,285.06 156.5,278.06" fill="#848380" stroke="#686765" stroke-width="0.25" />
      <polygon points="197.85,287.94 209.97,294.94 197.85,301.94 185.72,294.94" fill="#848380" stroke="#686765" stroke-width="0.25" />
      <polygon points="285.53,338.56 297.66,345.56 285.53,352.56 273.41,345.56" fill="#848380" stroke="#686765" stroke-width="0.25" />
      <polygon points="370.3,387.5 382.42,394.5 370.3,401.5 358.17,394.5" fill="#848380" stroke="#686765" stroke-width="0.25" />
      <polygon points="393.68,401 405.8,408 393.68,415 381.55,408" fill="#848380" stroke="#686765" stroke-width="0.25" />
      <polygon points="417.06,414.5 429.19,421.5 417.06,428.5 404.94,421.5" fill="#848380" stroke="#686765" stroke-width="0.25" />
      <polygon points="440.44,428 452.57,435 440.44,442 428.32,435" fill="#848380" stroke="#686765" stroke-width="0.25" />
      <polygon points="463.83,441.5 475.95,448.5 463.83,455.5 451.7,448.5" fill="#848380" stroke="#686765" stroke-width="0.25" />
      <polygon points="487.21,455 499.33,462 487.21,469 475.09,462" fill="#848380" stroke="#686765" stroke-width="0.25" />
      </g>

      <!-- 4. MECHANICAL SWITCHES LAYER -->
      <g
        id="layer-switches"
        :style="switchesStyle"
        filter="url(#layerShadow)"
        class="transition-transform duration-75"
      >
      <polygon points="242.99,208.5 241.26,202.5 230,209 230,216" fill="#D1D0CE" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="217.01,208.5 218.74,202.5 230,209 230,216" fill="#C2C1BF" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="230,196 241.26,202.5 230,209 218.74,202.5" fill="#ECEAE8" stroke="#BEBCBA" stroke-width="0.3" />
      <polygon points="230,196.3 233.81,198.5 230,200.7 226.19,198.5" fill="#F5F4F2" stroke="#B0AEA8" stroke-width="0.25" />
      <polygon points="266.37,222 264.64,216 253.38,222.5 253.38,229.5" fill="#D1D0CE" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="240.39,222 242.12,216 253.38,222.5 253.38,229.5" fill="#C2C1BF" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="253.38,209.5 264.64,216 253.38,222.5 242.12,216" fill="#ECEAE8" stroke="#BEBCBA" stroke-width="0.3" />
      <polygon points="253.38,209.8 257.19,212 253.38,214.2 249.57,212" fill="#F5F4F2" stroke="#B0AEA8" stroke-width="0.25" />
      <polygon points="289.76,235.5 288.02,229.5 276.77,236 276.77,243" fill="#D1D0CE" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="263.77,235.5 265.51,229.5 276.77,236 276.77,243" fill="#C2C1BF" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="276.77,223 288.02,229.5 276.77,236 265.51,229.5" fill="#ECEAE8" stroke="#BEBCBA" stroke-width="0.3" />
      <polygon points="276.77,223.3 280.58,225.5 276.77,227.7 272.95,225.5" fill="#F5F4F2" stroke="#B0AEA8" stroke-width="0.25" />
      <polygon points="313.14,249 311.41,243 300.15,249.5 300.15,256.5" fill="#D1D0CE" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="287.16,249 288.89,243 300.15,249.5 300.15,256.5" fill="#C2C1BF" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="300.15,236.5 311.41,243 300.15,249.5 288.89,243" fill="#ECEAE8" stroke="#BEBCBA" stroke-width="0.3" />
      <polygon points="300.15,236.8 303.96,239 300.15,241.2 296.34,239" fill="#F5F4F2" stroke="#B0AEA8" stroke-width="0.25" />
      <polygon points="336.52,262.5 334.79,256.5 323.53,263 323.53,270" fill="#D1D0CE" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="310.54,262.5 312.27,256.5 323.53,263 323.53,270" fill="#C2C1BF" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="323.53,250 334.79,256.5 323.53,263 312.27,256.5" fill="#ECEAE8" stroke="#BEBCBA" stroke-width="0.3" />
      <polygon points="323.53,250.3 327.34,252.5 323.53,254.7 319.72,252.5" fill="#F5F4F2" stroke="#B0AEA8" stroke-width="0.25" />
      <polygon points="359.9,276 358.17,270 346.91,276.5 346.91,283.5" fill="#D1D0CE" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="333.92,276 335.66,270 346.91,276.5 346.91,283.5" fill="#C2C1BF" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="346.91,263.5 358.17,270 346.91,276.5 335.66,270" fill="#ECEAE8" stroke="#BEBCBA" stroke-width="0.3" />
      <polygon points="346.91,263.8 350.72,266 346.91,268.2 343.1,266" fill="#F5F4F2" stroke="#B0AEA8" stroke-width="0.25" />
      <polygon points="383.29,289.5 381.55,283.5 370.3,290 370.3,297" fill="#D1D0CE" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="357.31,289.5 359.04,283.5 370.3,290 370.3,297" fill="#C2C1BF" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="370.3,277 381.55,283.5 370.3,290 359.04,283.5" fill="#ECEAE8" stroke="#BEBCBA" stroke-width="0.3" />
      <polygon points="370.3,277.3 374.11,279.5 370.3,281.7 366.49,279.5" fill="#F5F4F2" stroke="#B0AEA8" stroke-width="0.25" />
      <polygon points="406.67,303 404.94,297 393.68,303.5 393.68,310.5" fill="#D1D0CE" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="380.69,303 382.42,297 393.68,303.5 393.68,310.5" fill="#C2C1BF" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="393.68,290.5 404.94,297 393.68,303.5 382.42,297" fill="#ECEAE8" stroke="#BEBCBA" stroke-width="0.3" />
      <polygon points="393.68,290.8 397.49,293 393.68,295.2 389.87,293" fill="#F5F4F2" stroke="#B0AEA8" stroke-width="0.25" />
      <polygon points="430.05,316.5 428.32,310.5 417.06,317 417.06,324" fill="#D1D0CE" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="404.07,316.5 405.8,310.5 417.06,317 417.06,324" fill="#C2C1BF" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="417.06,304 428.32,310.5 417.06,317 405.8,310.5" fill="#ECEAE8" stroke="#BEBCBA" stroke-width="0.3" />
      <polygon points="417.06,304.3 420.87,306.5 417.06,308.7 413.25,306.5" fill="#F5F4F2" stroke="#B0AEA8" stroke-width="0.25" />
      <polygon points="453.43,330 451.7,324 440.44,330.5 440.44,337.5" fill="#D1D0CE" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="427.45,330 429.19,324 440.44,330.5 440.44,337.5" fill="#C2C1BF" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="440.44,317.5 451.7,324 440.44,330.5 429.19,324" fill="#ECEAE8" stroke="#BEBCBA" stroke-width="0.3" />
      <polygon points="440.44,317.8 444.25,320 440.44,322.2 436.63,320" fill="#F5F4F2" stroke="#B0AEA8" stroke-width="0.25" />
      <polygon points="476.82,343.5 475.09,337.5 463.83,344 463.83,351" fill="#D1D0CE" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="450.84,343.5 452.57,337.5 463.83,344 463.83,351" fill="#C2C1BF" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="463.83,331 475.09,337.5 463.83,344 452.57,337.5" fill="#ECEAE8" stroke="#BEBCBA" stroke-width="0.3" />
      <polygon points="463.83,331.3 467.64,333.5 463.83,335.7 460.02,333.5" fill="#F5F4F2" stroke="#B0AEA8" stroke-width="0.25" />
      <polygon points="500.2,357 498.47,351 487.21,357.5 487.21,364.5" fill="#D1D0CE" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="474.22,357 475.95,351 487.21,357.5 487.21,364.5" fill="#C2C1BF" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="487.21,344.5 498.47,351 487.21,357.5 475.95,351" fill="#ECEAE8" stroke="#BEBCBA" stroke-width="0.3" />
      <polygon points="487.21,344.8 491.02,347 487.21,349.2 483.4,347" fill="#F5F4F2" stroke="#B0AEA8" stroke-width="0.25" />
      <polygon points="523.58,370.5 521.85,364.5 510.59,371 510.59,378" fill="#D1D0CE" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="497.6,370.5 499.33,364.5 510.59,371 510.59,378" fill="#C2C1BF" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="510.59,358 521.85,364.5 510.59,371 499.33,364.5" fill="#ECEAE8" stroke="#BEBCBA" stroke-width="0.3" />
      <polygon points="510.59,358.3 514.4,360.5 510.59,362.7 506.78,360.5" fill="#F5F4F2" stroke="#B0AEA8" stroke-width="0.25" />
      <polygon points="558.66,390.75 556.92,384.75 545.67,391.25 545.67,398.25" fill="#D1D0CE" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="532.68,390.75 534.41,384.75 545.67,391.25 545.67,398.25" fill="#C2C1BF" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="545.67,378.25 556.92,384.75 545.67,391.25 534.41,384.75" fill="#ECEAE8" stroke="#BEBCBA" stroke-width="0.3" />
      <polygon points="545.67,378.55 549.48,380.75 545.67,382.95 541.86,380.75" fill="#F5F4F2" stroke="#B0AEA8" stroke-width="0.25" />
      <polygon points="593.73,411 592,405 580.74,411.5 580.74,418.5" fill="#D1D0CE" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="567.75,411 569.48,405 580.74,411.5 580.74,418.5" fill="#C2C1BF" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="580.74,398.5 592,405 580.74,411.5 569.48,405" fill="#ECEAE8" stroke="#BEBCBA" stroke-width="0.3" />
      <polygon points="580.74,398.8 584.55,401 580.74,403.2 576.93,401" fill="#F5F4F2" stroke="#B0AEA8" stroke-width="0.25" />
      <polygon points="225.45,225.38 223.72,219.38 212.46,225.88 212.46,232.88" fill="#D1D0CE" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="199.47,225.38 201.2,219.38 212.46,225.88 212.46,232.88" fill="#C2C1BF" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="212.46,212.88 223.72,219.38 212.46,225.88 201.2,219.38" fill="#ECEAE8" stroke="#BEBCBA" stroke-width="0.3" />
      <polygon points="212.46,213.18 216.27,215.38 212.46,217.57 208.65,215.38" fill="#F5F4F2" stroke="#B0AEA8" stroke-width="0.25" />
      <polygon points="254.68,242.25 252.95,236.25 241.69,242.75 241.69,249.75" fill="#D1D0CE" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="228.7,242.25 230.43,236.25 241.69,242.75 241.69,249.75" fill="#C2C1BF" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="241.69,229.75 252.95,236.25 241.69,242.75 230.43,236.25" fill="#ECEAE8" stroke="#BEBCBA" stroke-width="0.3" />
      <polygon points="241.69,230.05 245.5,232.25 241.69,234.45 237.88,232.25" fill="#F5F4F2" stroke="#B0AEA8" stroke-width="0.25" />
      <polygon points="278.06,255.75 276.33,249.75 265.07,256.25 265.07,263.25" fill="#D1D0CE" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="252.08,255.75 253.82,249.75 265.07,256.25 265.07,263.25" fill="#C2C1BF" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="265.07,243.25 276.33,249.75 265.07,256.25 253.82,249.75" fill="#ECEAE8" stroke="#BEBCBA" stroke-width="0.3" />
      <polygon points="265.07,243.55 268.88,245.75 265.07,247.95 261.26,245.75" fill="#F5F4F2" stroke="#B0AEA8" stroke-width="0.25" />
      <polygon points="301.45,269.25 299.72,263.25 288.46,269.75 288.46,276.75" fill="#D1D0CE" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="275.47,269.25 277.2,263.25 288.46,269.75 288.46,276.75" fill="#C2C1BF" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="288.46,256.75 299.72,263.25 288.46,269.75 277.2,263.25" fill="#ECEAE8" stroke="#BEBCBA" stroke-width="0.3" />
      <polygon points="288.46,257.05 292.27,259.25 288.46,261.45 284.65,259.25" fill="#F5F4F2" stroke="#B0AEA8" stroke-width="0.25" />
      <polygon points="324.83,282.75 323.1,276.75 311.84,283.25 311.84,290.25" fill="#D1D0CE" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="298.85,282.75 300.58,276.75 311.84,283.25 311.84,290.25" fill="#C2C1BF" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="311.84,270.25 323.1,276.75 311.84,283.25 300.58,276.75" fill="#ECEAE8" stroke="#BEBCBA" stroke-width="0.3" />
      <polygon points="311.84,270.55 315.65,272.75 311.84,274.95 308.03,272.75" fill="#F5F4F2" stroke="#B0AEA8" stroke-width="0.25" />
      <polygon points="348.21,296.25 346.48,290.25 335.22,296.75 335.22,303.75" fill="#D1D0CE" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="322.23,296.25 323.96,290.25 335.22,296.75 335.22,303.75" fill="#C2C1BF" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="335.22,283.75 346.48,290.25 335.22,296.75 323.96,290.25" fill="#ECEAE8" stroke="#BEBCBA" stroke-width="0.3" />
      <polygon points="335.22,284.05 339.03,286.25 335.22,288.45 331.41,286.25" fill="#F5F4F2" stroke="#B0AEA8" stroke-width="0.25" />
      <polygon points="371.6,309.75 369.86,303.75 358.6,310.25 358.6,317.25" fill="#D1D0CE" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="345.61,309.75 347.35,303.75 358.6,310.25 358.6,317.25" fill="#C2C1BF" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="358.6,297.25 369.86,303.75 358.6,310.25 347.35,303.75" fill="#ECEAE8" stroke="#BEBCBA" stroke-width="0.3" />
      <polygon points="358.6,297.55 362.42,299.75 358.6,301.95 354.79,299.75" fill="#F5F4F2" stroke="#B0AEA8" stroke-width="0.25" />
      <polygon points="394.98,323.25 393.25,317.25 381.99,323.75 381.99,330.75" fill="#D1D0CE" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="369,323.25 370.73,317.25 381.99,323.75 381.99,330.75" fill="#C2C1BF" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="381.99,310.75 393.25,317.25 381.99,323.75 370.73,317.25" fill="#ECEAE8" stroke="#BEBCBA" stroke-width="0.3" />
      <polygon points="381.99,311.05 385.8,313.25 381.99,315.45 378.18,313.25" fill="#F5F4F2" stroke="#B0AEA8" stroke-width="0.25" />
      <polygon points="418.36,336.75 416.63,330.75 405.37,337.25 405.37,344.25" fill="#D1D0CE" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="392.38,336.75 394.11,330.75 405.37,337.25 405.37,344.25" fill="#C2C1BF" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="405.37,324.25 416.63,330.75 405.37,337.25 394.11,330.75" fill="#ECEAE8" stroke="#BEBCBA" stroke-width="0.3" />
      <polygon points="405.37,324.55 409.18,326.75 405.37,328.95 401.56,326.75" fill="#F5F4F2" stroke="#B0AEA8" stroke-width="0.25" />
      <polygon points="441.74,350.25 440.01,344.25 428.75,350.75 428.75,357.75" fill="#D1D0CE" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="415.76,350.25 417.49,344.25 428.75,350.75 428.75,357.75" fill="#C2C1BF" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="428.75,337.75 440.01,344.25 428.75,350.75 417.49,344.25" fill="#ECEAE8" stroke="#BEBCBA" stroke-width="0.3" />
      <polygon points="428.75,338.05 432.56,340.25 428.75,342.45 424.94,340.25" fill="#F5F4F2" stroke="#B0AEA8" stroke-width="0.25" />
      <polygon points="465.13,363.75 463.39,357.75 452.14,364.25 452.14,371.25" fill="#D1D0CE" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="439.15,363.75 440.88,357.75 452.14,364.25 452.14,371.25" fill="#C2C1BF" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="452.14,351.25 463.39,357.75 452.14,364.25 440.88,357.75" fill="#ECEAE8" stroke="#BEBCBA" stroke-width="0.3" />
      <polygon points="452.14,351.55 455.95,353.75 452.14,355.95 448.32,353.75" fill="#F5F4F2" stroke="#B0AEA8" stroke-width="0.25" />
      <polygon points="488.51,377.25 486.78,371.25 475.52,377.75 475.52,384.75" fill="#D1D0CE" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="462.53,377.25 464.26,371.25 475.52,377.75 475.52,384.75" fill="#C2C1BF" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="475.52,364.75 486.78,371.25 475.52,377.75 464.26,371.25" fill="#ECEAE8" stroke="#BEBCBA" stroke-width="0.3" />
      <polygon points="475.52,365.05 479.33,367.25 475.52,369.45 471.71,367.25" fill="#F5F4F2" stroke="#B0AEA8" stroke-width="0.25" />
      <polygon points="511.89,390.75 510.16,384.75 498.9,391.25 498.9,398.25" fill="#D1D0CE" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="485.91,390.75 487.64,384.75 498.9,391.25 498.9,398.25" fill="#C2C1BF" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="498.9,378.25 510.16,384.75 498.9,391.25 487.64,384.75" fill="#ECEAE8" stroke="#BEBCBA" stroke-width="0.3" />
      <polygon points="498.9,378.55 502.71,380.75 498.9,382.95 495.09,380.75" fill="#F5F4F2" stroke="#B0AEA8" stroke-width="0.25" />
      <polygon points="541.12,407.63 539.39,401.63 528.13,408.13 528.13,415.13" fill="#D1D0CE" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="515.14,407.63 516.87,401.63 528.13,408.13 528.13,415.13" fill="#C2C1BF" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="528.13,395.13 539.39,401.63 528.13,408.13 516.87,401.63" fill="#ECEAE8" stroke="#BEBCBA" stroke-width="0.3" />
      <polygon points="528.13,395.43 531.94,397.63 528.13,399.82 524.32,397.63" fill="#F5F4F2" stroke="#B0AEA8" stroke-width="0.25" />
      <polygon points="570.35,424.5 568.62,418.5 557.36,425 557.36,432" fill="#D1D0CE" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="544.37,424.5 546.1,418.5 557.36,425 557.36,432" fill="#C2C1BF" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="557.36,412 568.62,418.5 557.36,425 546.1,418.5" fill="#ECEAE8" stroke="#BEBCBA" stroke-width="0.3" />
      <polygon points="557.36,412.3 561.17,414.5 557.36,416.7 553.55,414.5" fill="#F5F4F2" stroke="#B0AEA8" stroke-width="0.25" />
      <polygon points="204.99,240.56 203.26,234.56 192,241.06 192,248.06" fill="#D1D0CE" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="179.01,240.56 180.74,234.56 192,241.06 192,248.06" fill="#C2C1BF" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="192,228.06 203.26,234.56 192,241.06 180.74,234.56" fill="#ECEAE8" stroke="#BEBCBA" stroke-width="0.3" />
      <polygon points="192,228.36 195.81,230.56 192,232.76 188.19,230.56" fill="#F5F4F2" stroke="#B0AEA8" stroke-width="0.25" />
      <polygon points="237.14,259.13 235.41,253.13 224.15,259.63 224.15,266.63" fill="#D1D0CE" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="211.16,259.13 212.9,253.13 224.15,259.63 224.15,266.63" fill="#C2C1BF" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="224.15,246.63 235.41,253.13 224.15,259.63 212.9,253.13" fill="#ECEAE8" stroke="#BEBCBA" stroke-width="0.3" />
      <polygon points="224.15,246.93 227.96,249.13 224.15,251.32 220.34,249.13" fill="#F5F4F2" stroke="#B0AEA8" stroke-width="0.25" />
      <polygon points="260.53,272.63 258.8,266.63 247.54,273.13 247.54,280.13" fill="#D1D0CE" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="234.55,272.63 236.28,266.63 247.54,273.13 247.54,280.13" fill="#C2C1BF" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="247.54,260.13 258.8,266.63 247.54,273.13 236.28,266.63" fill="#ECEAE8" stroke="#BEBCBA" stroke-width="0.3" />
      <polygon points="247.54,260.43 251.35,262.63 247.54,264.82 243.73,262.63" fill="#F5F4F2" stroke="#B0AEA8" stroke-width="0.25" />
      <polygon points="283.91,286.13 282.18,280.13 270.92,286.63 270.92,293.63" fill="#D1D0CE" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="257.93,286.13 259.66,280.13 270.92,286.63 270.92,293.63" fill="#C2C1BF" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="270.92,273.63 282.18,280.13 270.92,286.63 259.66,280.13" fill="#ECEAE8" stroke="#BEBCBA" stroke-width="0.3" />
      <polygon points="270.92,273.93 274.73,276.13 270.92,278.32 267.11,276.13" fill="#F5F4F2" stroke="#B0AEA8" stroke-width="0.25" />
      <polygon points="307.29,299.63 305.56,293.63 294.3,300.13 294.3,307.13" fill="#D1D0CE" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="281.31,299.63 283.04,293.63 294.3,300.13 294.3,307.13" fill="#C2C1BF" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="294.3,287.13 305.56,293.63 294.3,300.13 283.04,293.63" fill="#ECEAE8" stroke="#BEBCBA" stroke-width="0.3" />
      <polygon points="294.3,287.43 298.11,289.63 294.3,291.82 290.49,289.63" fill="#F5F4F2" stroke="#B0AEA8" stroke-width="0.25" />
      <polygon points="330.68,313.13 328.94,307.13 317.69,313.63 317.69,320.63" fill="#D1D0CE" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="304.69,313.13 306.43,307.13 317.69,313.63 317.69,320.63" fill="#C2C1BF" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="317.69,300.63 328.94,307.13 317.69,313.63 306.43,307.13" fill="#ECEAE8" stroke="#BEBCBA" stroke-width="0.3" />
      <polygon points="317.69,300.93 321.5,303.13 317.69,305.32 313.87,303.13" fill="#F5F4F2" stroke="#B0AEA8" stroke-width="0.25" />
      <polygon points="354.06,326.63 352.33,320.63 341.07,327.13 341.07,334.13" fill="#D1D0CE" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="328.08,326.63 329.81,320.63 341.07,327.13 341.07,334.13" fill="#C2C1BF" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="341.07,314.13 352.33,320.63 341.07,327.13 329.81,320.63" fill="#ECEAE8" stroke="#BEBCBA" stroke-width="0.3" />
      <polygon points="341.07,314.43 344.88,316.63 341.07,318.82 337.26,316.63" fill="#F5F4F2" stroke="#B0AEA8" stroke-width="0.25" />
      <polygon points="377.44,340.13 375.71,334.13 364.45,340.63 364.45,347.63" fill="#D1D0CE" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="351.46,340.13 353.19,334.13 364.45,340.63 364.45,347.63" fill="#C2C1BF" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="364.45,327.63 375.71,334.13 364.45,340.63 353.19,334.13" fill="#ECEAE8" stroke="#BEBCBA" stroke-width="0.3" />
      <polygon points="364.45,327.93 368.26,330.13 364.45,332.32 360.64,330.13" fill="#F5F4F2" stroke="#B0AEA8" stroke-width="0.25" />
      <polygon points="400.82,353.63 399.09,347.63 387.83,354.13 387.83,361.13" fill="#D1D0CE" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="374.84,353.63 376.57,347.63 387.83,354.13 387.83,361.13" fill="#C2C1BF" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="387.83,341.13 399.09,347.63 387.83,354.13 376.57,347.63" fill="#ECEAE8" stroke="#BEBCBA" stroke-width="0.3" />
      <polygon points="387.83,341.43 391.64,343.63 387.83,345.82 384.02,343.63" fill="#F5F4F2" stroke="#B0AEA8" stroke-width="0.25" />
      <polygon points="424.21,367.13 422.47,361.13 411.22,367.63 411.22,374.63" fill="#D1D0CE" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="398.23,367.13 399.96,361.13 411.22,367.63 411.22,374.63" fill="#C2C1BF" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="411.22,354.63 422.47,361.13 411.22,367.63 399.96,361.13" fill="#ECEAE8" stroke="#BEBCBA" stroke-width="0.3" />
      <polygon points="411.22,354.93 415.03,357.13 411.22,359.32 407.41,357.13" fill="#F5F4F2" stroke="#B0AEA8" stroke-width="0.25" />
      <polygon points="447.59,380.63 445.86,374.63 434.6,381.13 434.6,388.13" fill="#D1D0CE" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="421.61,380.63 423.34,374.63 434.6,381.13 434.6,388.13" fill="#C2C1BF" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="434.6,368.13 445.86,374.63 434.6,381.13 423.34,374.63" fill="#ECEAE8" stroke="#BEBCBA" stroke-width="0.3" />
      <polygon points="434.6,368.43 438.41,370.63 434.6,372.82 430.79,370.63" fill="#F5F4F2" stroke="#B0AEA8" stroke-width="0.25" />
      <polygon points="470.97,394.13 469.24,388.13 457.98,394.63 457.98,401.63" fill="#D1D0CE" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="444.99,394.13 446.72,388.13 457.98,394.63 457.98,401.63" fill="#C2C1BF" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="457.98,381.63 469.24,388.13 457.98,394.63 446.72,388.13" fill="#ECEAE8" stroke="#BEBCBA" stroke-width="0.3" />
      <polygon points="457.98,381.93 461.79,384.13 457.98,386.32 454.17,384.13" fill="#F5F4F2" stroke="#B0AEA8" stroke-width="0.25" />
      <polygon points="508.97,416.06 507.24,410.06 495.98,416.56 495.98,423.56" fill="#D1D0CE" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="482.99,416.06 484.72,410.06 495.98,416.56 495.98,423.56" fill="#C2C1BF" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="495.98,403.56 507.24,410.06 495.98,416.56 484.72,410.06" fill="#ECEAE8" stroke="#BEBCBA" stroke-width="0.3" />
      <polygon points="495.98,403.86 499.79,406.06 495.98,408.26 492.17,406.06" fill="#F5F4F2" stroke="#B0AEA8" stroke-width="0.25" />
      <polygon points="546.97,438 545.23,432 533.97,438.5 533.97,445.5" fill="#D1D0CE" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="520.98,438 522.72,432 533.97,438.5 533.97,445.5" fill="#C2C1BF" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="533.97,425.5 545.23,432 533.97,438.5 522.72,432" fill="#ECEAE8" stroke="#BEBCBA" stroke-width="0.3" />
      <polygon points="533.97,425.8 537.79,428 533.97,430.2 530.16,428" fill="#F5F4F2" stroke="#B0AEA8" stroke-width="0.25" />
      <polygon points="187.46,257.44 185.72,251.44 174.47,257.94 174.47,264.94" fill="#D1D0CE" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="161.48,257.44 163.21,251.44 174.47,257.94 174.47,264.94" fill="#C2C1BF" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="174.47,244.94 185.72,251.44 174.47,257.94 163.21,251.44" fill="#ECEAE8" stroke="#BEBCBA" stroke-width="0.3" />
      <polygon points="174.47,245.24 178.28,247.44 174.47,249.64 170.66,247.44" fill="#F5F4F2" stroke="#B0AEA8" stroke-width="0.25" />
      <polygon points="225.45,279.38 223.72,273.38 212.46,279.88 212.46,286.88" fill="#D1D0CE" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="199.47,279.38 201.2,273.38 212.46,279.88 212.46,286.88" fill="#C2C1BF" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="212.46,266.88 223.72,273.38 212.46,279.88 201.2,273.38" fill="#ECEAE8" stroke="#BEBCBA" stroke-width="0.3" />
      <polygon points="212.46,267.18 216.27,269.38 212.46,271.57 208.65,269.38" fill="#F5F4F2" stroke="#B0AEA8" stroke-width="0.25" />
      <polygon points="248.84,292.88 247.1,286.88 235.85,293.38 235.85,300.38" fill="#D1D0CE" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="222.86,292.88 224.59,286.88 235.85,293.38 235.85,300.38" fill="#C2C1BF" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="235.85,280.38 247.1,286.88 235.85,293.38 224.59,286.88" fill="#ECEAE8" stroke="#BEBCBA" stroke-width="0.3" />
      <polygon points="235.85,280.68 239.66,282.88 235.85,285.07 232.04,282.88" fill="#F5F4F2" stroke="#B0AEA8" stroke-width="0.25" />
      <polygon points="272.22,306.38 270.49,300.38 259.23,306.88 259.23,313.88" fill="#D1D0CE" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="246.24,306.38 247.97,300.38 259.23,306.88 259.23,313.88" fill="#C2C1BF" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="259.23,293.88 270.49,300.38 259.23,306.88 247.97,300.38" fill="#ECEAE8" stroke="#BEBCBA" stroke-width="0.3" />
      <polygon points="259.23,294.18 263.04,296.38 259.23,298.57 255.42,296.38" fill="#F5F4F2" stroke="#B0AEA8" stroke-width="0.25" />
      <polygon points="295.6,319.88 293.87,313.88 282.61,320.38 282.61,327.38" fill="#D1D0CE" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="269.62,319.88 271.35,313.88 282.61,320.38 282.61,327.38" fill="#C2C1BF" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="282.61,307.38 293.87,313.88 282.61,320.38 271.35,313.88" fill="#ECEAE8" stroke="#BEBCBA" stroke-width="0.3" />
      <polygon points="282.61,307.68 286.42,309.88 282.61,312.07 278.8,309.88" fill="#F5F4F2" stroke="#B0AEA8" stroke-width="0.25" />
      <polygon points="318.98,333.38 317.25,327.38 305.99,333.88 305.99,340.88" fill="#D1D0CE" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="293,333.38 294.74,327.38 305.99,333.88 305.99,340.88" fill="#C2C1BF" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="305.99,320.88 317.25,327.38 305.99,333.88 294.74,327.38" fill="#ECEAE8" stroke="#BEBCBA" stroke-width="0.3" />
      <polygon points="305.99,321.18 309.8,323.38 305.99,325.57 302.18,323.38" fill="#F5F4F2" stroke="#B0AEA8" stroke-width="0.25" />
      <polygon points="342.37,346.88 340.63,340.88 329.38,347.38 329.38,354.38" fill="#D1D0CE" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="316.39,346.88 318.12,340.88 329.38,347.38 329.38,354.38" fill="#C2C1BF" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="329.38,334.38 340.63,340.88 329.38,347.38 318.12,340.88" fill="#ECEAE8" stroke="#BEBCBA" stroke-width="0.3" />
      <polygon points="329.38,334.68 333.19,336.88 329.38,339.07 325.57,336.88" fill="#F5F4F2" stroke="#B0AEA8" stroke-width="0.25" />
      <polygon points="365.75,360.38 364.02,354.38 352.76,360.88 352.76,367.88" fill="#D1D0CE" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="339.77,360.38 341.5,354.38 352.76,360.88 352.76,367.88" fill="#C2C1BF" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="352.76,347.88 364.02,354.38 352.76,360.88 341.5,354.38" fill="#ECEAE8" stroke="#BEBCBA" stroke-width="0.3" />
      <polygon points="352.76,348.18 356.57,350.38 352.76,352.57 348.95,350.38" fill="#F5F4F2" stroke="#B0AEA8" stroke-width="0.25" />
      <polygon points="389.13,373.88 387.4,367.88 376.14,374.38 376.14,381.38" fill="#D1D0CE" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="363.15,373.88 364.88,367.88 376.14,374.38 376.14,381.38" fill="#C2C1BF" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="376.14,361.38 387.4,367.88 376.14,374.38 364.88,367.88" fill="#ECEAE8" stroke="#BEBCBA" stroke-width="0.3" />
      <polygon points="376.14,361.68 379.95,363.88 376.14,366.07 372.33,363.88" fill="#F5F4F2" stroke="#B0AEA8" stroke-width="0.25" />
      <polygon points="412.51,387.38 410.78,381.38 399.52,387.88 399.52,394.88" fill="#D1D0CE" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="386.53,387.38 388.27,381.38 399.52,387.88 399.52,394.88" fill="#C2C1BF" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="399.52,374.88 410.78,381.38 399.52,387.88 388.27,381.38" fill="#ECEAE8" stroke="#BEBCBA" stroke-width="0.3" />
      <polygon points="399.52,375.18 403.33,377.38 399.52,379.57 395.71,377.38" fill="#F5F4F2" stroke="#B0AEA8" stroke-width="0.25" />
      <polygon points="435.9,400.88 434.17,394.88 422.91,401.38 422.91,408.38" fill="#D1D0CE" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="409.92,400.88 411.65,394.88 422.91,401.38 422.91,408.38" fill="#C2C1BF" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="422.91,388.38 434.17,394.88 422.91,401.38 411.65,394.88" fill="#ECEAE8" stroke="#BEBCBA" stroke-width="0.3" />
      <polygon points="422.91,388.68 426.72,390.88 422.91,393.07 419.1,390.88" fill="#F5F4F2" stroke="#B0AEA8" stroke-width="0.25" />
      <polygon points="468.05,419.44 466.32,413.44 455.06,419.94 455.06,426.94" fill="#D1D0CE" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="442.07,419.44 443.8,413.44 455.06,419.94 455.06,426.94" fill="#C2C1BF" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="455.06,406.94 466.32,413.44 455.06,419.94 443.8,413.44" fill="#ECEAE8" stroke="#BEBCBA" stroke-width="0.3" />
      <polygon points="455.06,407.24 458.87,409.44 455.06,411.64 451.25,409.44" fill="#F5F4F2" stroke="#B0AEA8" stroke-width="0.25" />
      <polygon points="500.2,438 498.47,432 487.21,438.5 487.21,445.5" fill="#D1D0CE" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="474.22,438 475.95,432 487.21,438.5 487.21,445.5" fill="#C2C1BF" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="487.21,425.5 498.47,432 487.21,438.5 475.95,432" fill="#ECEAE8" stroke="#BEBCBA" stroke-width="0.3" />
      <polygon points="487.21,425.8 491.02,428 487.21,430.2 483.4,428" fill="#F5F4F2" stroke="#B0AEA8" stroke-width="0.25" />
      <polygon points="523.58,451.5 521.85,445.5 510.59,452 510.59,459" fill="#D1D0CE" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="497.6,451.5 499.33,445.5 510.59,452 510.59,459" fill="#C2C1BF" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="510.59,439 521.85,445.5 510.59,452 499.33,445.5" fill="#ECEAE8" stroke="#BEBCBA" stroke-width="0.3" />
      <polygon points="510.59,439.3 514.4,441.5 510.59,443.7 506.78,441.5" fill="#F5F4F2" stroke="#B0AEA8" stroke-width="0.25" />
      <polygon points="152.38,264.19 150.65,258.19 139.39,264.69 139.39,271.69" fill="#D1D0CE" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="126.4,264.19 128.13,258.19 139.39,264.69 139.39,271.69" fill="#C2C1BF" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="139.39,251.69 150.65,258.19 139.39,264.69 128.13,258.19" fill="#ECEAE8" stroke="#BEBCBA" stroke-width="0.3" />
      <polygon points="139.39,251.99 143.2,254.19 139.39,256.39 135.58,254.19" fill="#F5F4F2" stroke="#B0AEA8" stroke-width="0.25" />
      <polygon points="181.61,281.06 179.88,275.06 168.62,281.56 168.62,288.56" fill="#D1D0CE" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="155.63,281.06 157.36,275.06 168.62,281.56 168.62,288.56" fill="#C2C1BF" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="168.62,268.56 179.88,275.06 168.62,281.56 157.36,275.06" fill="#ECEAE8" stroke="#BEBCBA" stroke-width="0.3" />
      <polygon points="168.62,268.86 172.43,271.06 168.62,273.26 164.81,271.06" fill="#F5F4F2" stroke="#B0AEA8" stroke-width="0.25" />
      <polygon points="210.84,297.94 209.11,291.94 197.85,298.44 197.85,305.44" fill="#D1D0CE" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="184.86,297.94 186.59,291.94 197.85,298.44 197.85,305.44" fill="#C2C1BF" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="197.85,285.44 209.11,291.94 197.85,298.44 186.59,291.94" fill="#ECEAE8" stroke="#BEBCBA" stroke-width="0.3" />
      <polygon points="197.85,285.74 201.66,287.94 197.85,290.14 194.04,287.94" fill="#F5F4F2" stroke="#B0AEA8" stroke-width="0.25" />
      <polygon points="298.52,348.56 296.79,342.56 285.53,349.06 285.53,356.06" fill="#D1D0CE" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="272.54,348.56 274.28,342.56 285.53,349.06 285.53,356.06" fill="#C2C1BF" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="285.53,336.06 296.79,342.56 285.53,349.06 274.28,342.56" fill="#ECEAE8" stroke="#BEBCBA" stroke-width="0.3" />
      <polygon points="285.53,336.36 289.34,338.56 285.53,340.76 281.72,338.56" fill="#F5F4F2" stroke="#B0AEA8" stroke-width="0.25" />
      <polygon points="383.29,397.5 381.55,391.5 370.3,398 370.3,405" fill="#D1D0CE" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="357.31,397.5 359.04,391.5 370.3,398 370.3,405" fill="#C2C1BF" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="370.3,385 381.55,391.5 370.3,398 359.04,391.5" fill="#ECEAE8" stroke="#BEBCBA" stroke-width="0.3" />
      <polygon points="370.3,385.3 374.11,387.5 370.3,389.7 366.49,387.5" fill="#F5F4F2" stroke="#B0AEA8" stroke-width="0.25" />
      <polygon points="406.67,411 404.94,405 393.68,411.5 393.68,418.5" fill="#D1D0CE" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="380.69,411 382.42,405 393.68,411.5 393.68,418.5" fill="#C2C1BF" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="393.68,398.5 404.94,405 393.68,411.5 382.42,405" fill="#ECEAE8" stroke="#BEBCBA" stroke-width="0.3" />
      <polygon points="393.68,398.8 397.49,401 393.68,403.2 389.87,401" fill="#F5F4F2" stroke="#B0AEA8" stroke-width="0.25" />
      <polygon points="430.05,424.5 428.32,418.5 417.06,425 417.06,432" fill="#D1D0CE" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="404.07,424.5 405.8,418.5 417.06,425 417.06,432" fill="#C2C1BF" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="417.06,412 428.32,418.5 417.06,425 405.8,418.5" fill="#ECEAE8" stroke="#BEBCBA" stroke-width="0.3" />
      <polygon points="417.06,412.3 420.87,414.5 417.06,416.7 413.25,414.5" fill="#F5F4F2" stroke="#B0AEA8" stroke-width="0.25" />
      <polygon points="453.43,438 451.7,432 440.44,438.5 440.44,445.5" fill="#D1D0CE" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="427.45,438 429.19,432 440.44,438.5 440.44,445.5" fill="#C2C1BF" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="440.44,425.5 451.7,432 440.44,438.5 429.19,432" fill="#ECEAE8" stroke="#BEBCBA" stroke-width="0.3" />
      <polygon points="440.44,425.8 444.25,428 440.44,430.2 436.63,428" fill="#F5F4F2" stroke="#B0AEA8" stroke-width="0.25" />
      <polygon points="476.82,451.5 475.09,445.5 463.83,452 463.83,459" fill="#D1D0CE" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="450.84,451.5 452.57,445.5 463.83,452 463.83,459" fill="#C2C1BF" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="463.83,439 475.09,445.5 463.83,452 452.57,445.5" fill="#ECEAE8" stroke="#BEBCBA" stroke-width="0.3" />
      <polygon points="463.83,439.3 467.64,441.5 463.83,443.7 460.02,441.5" fill="#F5F4F2" stroke="#B0AEA8" stroke-width="0.25" />
      <polygon points="500.2,465 498.47,459 487.21,465.5 487.21,472.5" fill="#D1D0CE" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="474.22,465 475.95,459 487.21,465.5 487.21,472.5" fill="#C2C1BF" stroke="#BEBCBA" stroke-width="0.25" />
      <polygon points="487.21,452.5 498.47,459 487.21,465.5 475.95,459" fill="#ECEAE8" stroke="#BEBCBA" stroke-width="0.3" />
      <polygon points="487.21,452.8 491.02,455 487.21,457.2 483.4,455" fill="#F5F4F2" stroke="#B0AEA8" stroke-width="0.25" />
      </g>

      <!-- 5. KEYCAPS LAYER (Row-major isometric depth order + 16-Column Wave) -->
      <g id="layer-keycaps" filter="url(#layerShadow)">
      <g :style="columnStyles[0]" class="transition-transform duration-75">
        <polygon points="252,208.5 247.84,197.5 230,207.8 230,221.2" fill="#C50000" stroke="#8F1016" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="208,208.5 212.16,197.5 230,207.8 230,221.2" fill="#A80000" stroke="#8F1016" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="230,187.2 247.84,197.5 230,207.8 212.16,197.5" fill="#ED1B24" stroke="#8F1016" stroke-width="0.4" stroke-linejoin="round" />
      </g>
      <g :style="columnStyles[1]" class="transition-transform duration-75">
        <polygon points="275.38,222 271.22,211 253.38,221.3 253.38,234.7" fill="#DFDEDC" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="231.39,222 235.54,211 253.38,221.3 253.38,234.7" fill="#D0CECA" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="253.38,200.7 271.22,211 253.38,221.3 235.54,211" fill="#FAF9F8" stroke="#C2C0BC" stroke-width="0.4" stroke-linejoin="round" />
      </g>
      <g :style="columnStyles[2]" class="transition-transform duration-75">
        <polygon points="298.76,235.5 294.61,224.5 276.77,234.8 276.77,248.2" fill="#DFDEDC" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="254.77,235.5 258.93,224.5 276.77,234.8 276.77,248.2" fill="#D0CECA" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="276.77,214.2 294.61,224.5 276.77,234.8 258.93,224.5" fill="#FAF9F8" stroke="#C2C0BC" stroke-width="0.4" stroke-linejoin="round" />
      </g>
      <g :style="columnStyles[3]" class="transition-transform duration-75">
        <polygon points="322.15,249 317.99,238 300.15,248.3 300.15,261.7" fill="#DFDEDC" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="278.15,249 282.31,238 300.15,248.3 300.15,261.7" fill="#D0CECA" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="300.15,227.7 317.99,238 300.15,248.3 282.31,238" fill="#FAF9F8" stroke="#C2C0BC" stroke-width="0.4" stroke-linejoin="round" />
      </g>
      <g :style="columnStyles[4]" class="transition-transform duration-75">
        <polygon points="345.53,262.5 341.37,251.5 323.53,261.8 323.53,275.2" fill="#DFDEDC" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="301.53,262.5 305.69,251.5 323.53,261.8 323.53,275.2" fill="#D0CECA" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="323.53,241.2 341.37,251.5 323.53,261.8 305.69,251.5" fill="#FAF9F8" stroke="#C2C0BC" stroke-width="0.4" stroke-linejoin="round" />
      </g>
      <g :style="columnStyles[5]" class="transition-transform duration-75">
        <polygon points="368.91,276 364.75,265 346.91,275.3 346.91,288.7" fill="#DFDEDC" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="324.92,276 329.07,265 346.91,275.3 346.91,288.7" fill="#D0CECA" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="346.91,254.7 364.75,265 346.91,275.3 329.07,265" fill="#FAF9F8" stroke="#C2C0BC" stroke-width="0.4" stroke-linejoin="round" />
      </g>
      <g :style="columnStyles[6]" class="transition-transform duration-75">
        <polygon points="392.29,289.5 388.14,278.5 370.3,288.8 370.3,302.2" fill="#DFDEDC" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="348.3,289.5 352.46,278.5 370.3,288.8 370.3,302.2" fill="#D0CECA" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="370.3,268.2 388.14,278.5 370.3,288.8 352.46,278.5" fill="#FAF9F8" stroke="#C2C0BC" stroke-width="0.4" stroke-linejoin="round" />
      </g>
      <g :style="columnStyles[7]" class="transition-transform duration-75">
        <polygon points="415.68,303 411.52,292 393.68,302.3 393.68,315.7" fill="#DFDEDC" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="371.68,303 375.84,292 393.68,302.3 393.68,315.7" fill="#D0CECA" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="393.68,281.7 411.52,292 393.68,302.3 375.84,292" fill="#FAF9F8" stroke="#C2C0BC" stroke-width="0.4" stroke-linejoin="round" />
      </g>
      <g :style="columnStyles[8]" class="transition-transform duration-75">
        <polygon points="439.06,316.5 434.9,305.5 417.06,315.8 417.06,329.2" fill="#DFDEDC" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="395.06,316.5 399.22,305.5 417.06,315.8 417.06,329.2" fill="#D0CECA" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="417.06,295.2 434.9,305.5 417.06,315.8 399.22,305.5" fill="#FAF9F8" stroke="#C2C0BC" stroke-width="0.4" stroke-linejoin="round" />
      </g>
      <g :style="columnStyles[9]" class="transition-transform duration-75">
        <polygon points="462.44,330 458.28,319 440.44,329.3 440.44,342.7" fill="#DFDEDC" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="418.45,330 422.6,319 440.44,329.3 440.44,342.7" fill="#D0CECA" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="440.44,308.7 458.28,319 440.44,329.3 422.6,319" fill="#FAF9F8" stroke="#C2C0BC" stroke-width="0.4" stroke-linejoin="round" />
      </g>
      <g :style="columnStyles[10]" class="transition-transform duration-75">
        <polygon points="485.82,343.5 481.67,332.5 463.83,342.8 463.83,356.2" fill="#DFDEDC" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="441.83,343.5 445.99,332.5 463.83,342.8 463.83,356.2" fill="#D0CECA" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="463.83,322.2 481.67,332.5 463.83,342.8 445.99,332.5" fill="#FAF9F8" stroke="#C2C0BC" stroke-width="0.4" stroke-linejoin="round" />
      </g>
      <g :style="columnStyles[11]" class="transition-transform duration-75">
        <polygon points="509.21,357 505.05,346 487.21,356.3 487.21,369.7" fill="#DFDEDC" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="465.21,357 469.37,346 487.21,356.3 487.21,369.7" fill="#D0CECA" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="487.21,335.7 505.05,346 487.21,356.3 469.37,346" fill="#FAF9F8" stroke="#C2C0BC" stroke-width="0.4" stroke-linejoin="round" />
      </g>
      <g :style="columnStyles[12]" class="transition-transform duration-75">
        <polygon points="532.59,370.5 528.43,359.5 510.59,369.8 510.59,383.2" fill="#DFDEDC" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="488.6,370.5 492.75,359.5 510.59,369.8 510.59,383.2" fill="#D0CECA" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="510.59,349.2 528.43,359.5 510.59,369.8 492.75,359.5" fill="#FAF9F8" stroke="#C2C0BC" stroke-width="0.4" stroke-linejoin="round" />
      </g>
      <g :style="columnStyles[14]" class="transition-transform duration-75">
        <polygon points="579.35,397.5 575.2,386.5 557.36,396.8 557.36,410.2" fill="#D4D3D0" stroke="#B8B6B2" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="511.98,384 516.13,373 557.36,396.8 557.36,410.2" fill="#C4C2BF" stroke="#B8B6B2" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="533.97,362.7 575.2,386.5 557.36,396.8 516.13,373" fill="#EBEAE8" stroke="#B8B6B2" stroke-width="0.4" stroke-linejoin="round" />
      </g>
      <g :style="columnStyles[15]" class="transition-transform duration-75">
        <polygon points="602.74,411 598.58,400 580.74,410.3 580.74,423.7" fill="#D4D3D0" stroke="#B8B6B2" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="558.74,411 562.9,400 580.74,410.3 580.74,423.7" fill="#C4C2BF" stroke="#B8B6B2" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="580.74,389.7 598.58,400 580.74,410.3 562.9,400" fill="#EBEAE8" stroke="#B8B6B2" stroke-width="0.4" stroke-linejoin="round" />
      </g>
      <g :style="columnStyles[0]" class="transition-transform duration-75">
        <polygon points="240.31,228.75 236.15,217.75 218.31,228.05 218.31,241.45" fill="#D4D3D0" stroke="#B8B6B2" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="184.62,222 188.78,211 218.31,228.05 218.31,241.45" fill="#C4C2BF" stroke="#B8B6B2" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="206.62,200.7 236.15,217.75 218.31,228.05 188.78,211" fill="#EBEAE8" stroke="#B8B6B2" stroke-width="0.4" stroke-linejoin="round" />
      </g>
      <g :style="columnStyles[2]" class="transition-transform duration-75">
        <polygon points="263.69,242.25 259.53,231.25 241.69,241.55 241.69,254.95" fill="#DFDEDC" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="219.69,242.25 223.85,231.25 241.69,241.55 241.69,254.95" fill="#D0CECA" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="241.69,220.95 259.53,231.25 241.69,241.55 223.85,231.25" fill="#FAF9F8" stroke="#C2C0BC" stroke-width="0.4" stroke-linejoin="round" />
      </g>
      <g :style="columnStyles[3]" class="transition-transform duration-75">
        <polygon points="287.07,255.75 282.91,244.75 265.07,255.05 265.07,268.45" fill="#DFDEDC" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="243.08,255.75 247.23,244.75 265.07,255.05 265.07,268.45" fill="#D0CECA" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="265.07,234.45 282.91,244.75 265.07,255.05 247.23,244.75" fill="#FAF9F8" stroke="#C2C0BC" stroke-width="0.4" stroke-linejoin="round" />
      </g>
      <g :style="columnStyles[4]" class="transition-transform duration-75">
        <polygon points="310.45,269.25 306.3,258.25 288.46,268.55 288.46,281.95" fill="#DFDEDC" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="266.46,269.25 270.62,258.25 288.46,268.55 288.46,281.95" fill="#D0CECA" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="288.46,247.95 306.3,258.25 288.46,268.55 270.62,258.25" fill="#FAF9F8" stroke="#C2C0BC" stroke-width="0.4" stroke-linejoin="round" />
      </g>
      <g :style="columnStyles[5]" class="transition-transform duration-75">
        <polygon points="333.84,282.75 329.68,271.75 311.84,282.05 311.84,295.45" fill="#DFDEDC" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="289.84,282.75 294,271.75 311.84,282.05 311.84,295.45" fill="#D0CECA" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="311.84,261.45 329.68,271.75 311.84,282.05 294,271.75" fill="#FAF9F8" stroke="#C2C0BC" stroke-width="0.4" stroke-linejoin="round" />
      </g>
      <g :style="columnStyles[6]" class="transition-transform duration-75">
        <polygon points="357.22,296.25 353.06,285.25 335.22,295.55 335.22,308.95" fill="#DFDEDC" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="313.23,296.25 317.38,285.25 335.22,295.55 335.22,308.95" fill="#D0CECA" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="335.22,274.95 353.06,285.25 335.22,295.55 317.38,285.25" fill="#FAF9F8" stroke="#C2C0BC" stroke-width="0.4" stroke-linejoin="round" />
      </g>
      <g :style="columnStyles[7]" class="transition-transform duration-75">
        <polygon points="380.6,309.75 376.44,298.75 358.6,309.05 358.6,322.45" fill="#DFDEDC" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="336.61,309.75 340.76,298.75 358.6,309.05 358.6,322.45" fill="#D0CECA" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="358.6,288.45 376.44,298.75 358.6,309.05 340.76,298.75" fill="#FAF9F8" stroke="#C2C0BC" stroke-width="0.4" stroke-linejoin="round" />
      </g>
      <g :style="columnStyles[8]" class="transition-transform duration-75">
        <polygon points="403.98,323.25 399.83,312.25 381.99,322.55 381.99,335.95" fill="#DFDEDC" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="359.99,323.25 364.15,312.25 381.99,322.55 381.99,335.95" fill="#D0CECA" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="381.99,301.95 399.83,312.25 381.99,322.55 364.15,312.25" fill="#FAF9F8" stroke="#C2C0BC" stroke-width="0.4" stroke-linejoin="round" />
      </g>
      <g :style="columnStyles[9]" class="transition-transform duration-75">
        <polygon points="427.37,336.75 423.21,325.75 405.37,336.05 405.37,349.45" fill="#DFDEDC" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="383.37,336.75 387.53,325.75 405.37,336.05 405.37,349.45" fill="#D0CECA" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="405.37,315.45 423.21,325.75 405.37,336.05 387.53,325.75" fill="#FAF9F8" stroke="#C2C0BC" stroke-width="0.4" stroke-linejoin="round" />
      </g>
      <g :style="columnStyles[10]" class="transition-transform duration-75">
        <polygon points="450.75,350.25 446.59,339.25 428.75,349.55 428.75,362.95" fill="#DFDEDC" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="406.76,350.25 410.91,339.25 428.75,349.55 428.75,362.95" fill="#D0CECA" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="428.75,328.95 446.59,339.25 428.75,349.55 410.91,339.25" fill="#FAF9F8" stroke="#C2C0BC" stroke-width="0.4" stroke-linejoin="round" />
      </g>
      <g :style="columnStyles[11]" class="transition-transform duration-75">
        <polygon points="474.13,363.75 469.98,352.75 452.14,363.05 452.14,376.45" fill="#DFDEDC" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="430.14,363.75 434.3,352.75 452.14,363.05 452.14,376.45" fill="#D0CECA" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="452.14,342.45 469.98,352.75 452.14,363.05 434.3,352.75" fill="#FAF9F8" stroke="#C2C0BC" stroke-width="0.4" stroke-linejoin="round" />
      </g>
      <g :style="columnStyles[12]" class="transition-transform duration-75">
        <polygon points="497.52,377.25 493.36,366.25 475.52,376.55 475.52,389.95" fill="#DFDEDC" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="453.52,377.25 457.68,366.25 475.52,376.55 475.52,389.95" fill="#D0CECA" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="475.52,355.95 493.36,366.25 475.52,376.55 457.68,366.25" fill="#FAF9F8" stroke="#C2C0BC" stroke-width="0.4" stroke-linejoin="round" />
      </g>
      <g :style="columnStyles[13]" class="transition-transform duration-75">
        <polygon points="520.9,390.75 516.74,379.75 498.9,390.05 498.9,403.45" fill="#DFDEDC" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="476.9,390.75 481.06,379.75 498.9,390.05 498.9,403.45" fill="#D0CECA" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="498.9,369.45 516.74,379.75 498.9,390.05 481.06,379.75" fill="#FAF9F8" stroke="#C2C0BC" stroke-width="0.4" stroke-linejoin="round" />
      </g>
      <g :style="columnStyles[14]" class="transition-transform duration-75">
        <polygon points="555.97,411 551.81,400 533.97,410.3 533.97,423.7" fill="#D4D3D0" stroke="#B8B6B2" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="500.29,404.25 504.44,393.25 533.97,410.3 533.97,423.7" fill="#C4C2BF" stroke="#B8B6B2" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="522.28,382.95 551.81,400 533.97,410.3 504.44,393.25" fill="#EBEAE8" stroke="#B8B6B2" stroke-width="0.4" stroke-linejoin="round" />
      </g>
      <g :style="columnStyles[15]" class="transition-transform duration-75">
        <polygon points="579.35,424.5 575.2,413.5 557.36,423.8 557.36,437.2" fill="#D4D3D0" stroke="#B8B6B2" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="535.36,424.5 539.52,413.5 557.36,423.8 557.36,437.2" fill="#C4C2BF" stroke="#B8B6B2" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="557.36,403.2 575.2,413.5 557.36,423.8 539.52,413.5" fill="#EBEAE8" stroke="#B8B6B2" stroke-width="0.4" stroke-linejoin="round" />
      </g>
      <g :style="columnStyles[0]" class="transition-transform duration-75">
        <polygon points="222.77,245.63 218.61,234.63 200.77,244.93 200.77,258.32" fill="#D4D3D0" stroke="#B8B6B2" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="161.24,235.5 165.39,224.5 200.77,244.93 200.77,258.32" fill="#C4C2BF" stroke="#B8B6B2" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="183.23,214.2 218.61,234.63 200.77,244.93 165.39,224.5" fill="#EBEAE8" stroke="#B8B6B2" stroke-width="0.4" stroke-linejoin="round" />
      </g>
      <g :style="columnStyles[2]" class="transition-transform duration-75">
        <polygon points="246.15,259.13 241.99,248.13 224.15,258.43 224.15,271.82" fill="#DFDEDC" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="202.16,259.13 206.31,248.13 224.15,258.43 224.15,271.82" fill="#D0CECA" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="224.15,237.82 241.99,248.13 224.15,258.43 206.31,248.13" fill="#FAF9F8" stroke="#C2C0BC" stroke-width="0.4" stroke-linejoin="round" />
      </g>
      <g :style="columnStyles[3]" class="transition-transform duration-75">
        <polygon points="269.53,272.63 265.38,261.63 247.54,271.93 247.54,285.32" fill="#DFDEDC" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="225.54,272.63 229.7,261.63 247.54,271.93 247.54,285.32" fill="#D0CECA" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="247.54,251.32 265.38,261.63 247.54,271.93 229.7,261.63" fill="#FAF9F8" stroke="#C2C0BC" stroke-width="0.4" stroke-linejoin="round" />
      </g>
      <g :style="columnStyles[4]" class="transition-transform duration-75">
        <polygon points="292.92,286.13 288.76,275.13 270.92,285.43 270.92,298.83" fill="#DFDEDC" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="248.92,286.13 253.08,275.13 270.92,285.43 270.92,298.83" fill="#D0CECA" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="270.92,264.82 288.76,275.13 270.92,285.43 253.08,275.13" fill="#FAF9F8" stroke="#C2C0BC" stroke-width="0.4" stroke-linejoin="round" />
      </g>
      <g :style="columnStyles[5]" class="transition-transform duration-75">
        <polygon points="316.3,299.63 312.14,288.63 294.3,298.93 294.3,312.33" fill="#DFDEDC" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="272.31,299.63 276.46,288.63 294.3,298.93 294.3,312.33" fill="#D0CECA" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="294.3,278.32 312.14,288.63 294.3,298.93 276.46,288.63" fill="#FAF9F8" stroke="#C2C0BC" stroke-width="0.4" stroke-linejoin="round" />
      </g>
      <g :style="columnStyles[6]" class="transition-transform duration-75">
        <polygon points="339.68,313.13 335.53,302.13 317.69,312.43 317.69,325.83" fill="#DFDEDC" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="295.69,313.13 299.84,302.13 317.69,312.43 317.69,325.83" fill="#D0CECA" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="317.69,291.82 335.53,302.13 317.69,312.43 299.84,302.13" fill="#FAF9F8" stroke="#C2C0BC" stroke-width="0.4" stroke-linejoin="round" />
      </g>
      <g :style="columnStyles[7]" class="transition-transform duration-75">
        <polygon points="363.06,326.63 358.91,315.63 341.07,325.93 341.07,339.33" fill="#DFDEDC" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="319.07,326.63 323.23,315.63 341.07,325.93 341.07,339.33" fill="#D0CECA" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="341.07,305.32 358.91,315.63 341.07,325.93 323.23,315.63" fill="#FAF9F8" stroke="#C2C0BC" stroke-width="0.4" stroke-linejoin="round" />
      </g>
      <g :style="columnStyles[8]" class="transition-transform duration-75">
        <polygon points="386.45,340.13 382.29,329.13 364.45,339.43 364.45,352.83" fill="#DFDEDC" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="342.45,340.13 346.61,329.13 364.45,339.43 364.45,352.83" fill="#D0CECA" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="364.45,318.83 382.29,329.13 364.45,339.43 346.61,329.13" fill="#FAF9F8" stroke="#C2C0BC" stroke-width="0.4" stroke-linejoin="round" />
      </g>
      <g :style="columnStyles[9]" class="transition-transform duration-75">
        <polygon points="409.83,353.63 405.67,342.63 387.83,352.93 387.83,366.32" fill="#DFDEDC" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="365.84,353.63 369.99,342.63 387.83,352.93 387.83,366.32" fill="#D0CECA" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="387.83,332.33 405.67,342.63 387.83,352.93 369.99,342.63" fill="#FAF9F8" stroke="#C2C0BC" stroke-width="0.4" stroke-linejoin="round" />
      </g>
      <g :style="columnStyles[10]" class="transition-transform duration-75">
        <polygon points="433.21,367.13 429.06,356.13 411.22,366.43 411.22,379.82" fill="#DFDEDC" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="389.22,367.13 393.38,356.13 411.22,366.43 411.22,379.82" fill="#D0CECA" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="411.22,345.82 429.06,356.13 411.22,366.43 393.38,356.13" fill="#FAF9F8" stroke="#C2C0BC" stroke-width="0.4" stroke-linejoin="round" />
      </g>
      <g :style="columnStyles[11]" class="transition-transform duration-75">
        <polygon points="456.6,380.63 452.44,369.63 434.6,379.93 434.6,393.32" fill="#DFDEDC" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="412.6,380.63 416.76,369.63 434.6,379.93 434.6,393.32" fill="#D0CECA" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="434.6,359.32 452.44,369.63 434.6,379.93 416.76,369.63" fill="#FAF9F8" stroke="#C2C0BC" stroke-width="0.4" stroke-linejoin="round" />
      </g>
      <g :style="columnStyles[12]" class="transition-transform duration-75">
        <polygon points="479.98,394.13 475.82,383.13 457.98,393.43 457.98,406.82" fill="#DFDEDC" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="435.98,394.13 440.14,383.13 457.98,393.43 457.98,406.82" fill="#D0CECA" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="457.98,372.82 475.82,383.13 457.98,393.43 440.14,383.13" fill="#FAF9F8" stroke="#C2C0BC" stroke-width="0.4" stroke-linejoin="round" />
      </g>
      <g :style="columnStyles[13]" class="transition-transform duration-75">
        <polygon points="532.59,424.5 528.43,413.5 510.59,423.8 510.59,437.2" fill="#D4D3D0" stroke="#B8B6B2" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="459.37,407.63 463.52,396.63 510.59,423.8 510.59,437.2" fill="#C4C2BF" stroke="#B8B6B2" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="481.36,386.32 528.43,413.5 510.59,423.8 463.52,396.63" fill="#EBEAE8" stroke="#B8B6B2" stroke-width="0.4" stroke-linejoin="round" />
      </g>
      <g :style="columnStyles[15]" class="transition-transform duration-75">
        <polygon points="555.97,438 551.81,427 533.97,437.3 533.97,450.7" fill="#D4D3D0" stroke="#B8B6B2" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="511.98,438 516.13,427 533.97,437.3 533.97,450.7" fill="#C4C2BF" stroke="#B8B6B2" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="533.97,416.7 551.81,427 533.97,437.3 516.13,427" fill="#EBEAE8" stroke="#B8B6B2" stroke-width="0.4" stroke-linejoin="round" />
      </g>
      <g :style="columnStyles[1]" class="transition-transform duration-75">
        <polygon points="211.08,265.88 206.92,254.88 189.08,265.18 189.08,278.57" fill="#D4D3D0" stroke="#B8B6B2" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="137.85,249 142.01,238 189.08,265.18 189.08,278.57" fill="#C4C2BF" stroke="#B8B6B2" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="159.85,227.7 206.92,254.88 189.08,265.18 142.01,238" fill="#EBEAE8" stroke="#B8B6B2" stroke-width="0.4" stroke-linejoin="round" />
      </g>
      <g :style="columnStyles[2]" class="transition-transform duration-75">
        <polygon points="234.46,279.38 230.3,268.38 212.46,278.68 212.46,292.07" fill="#DFDEDC" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="190.47,279.38 194.62,268.38 212.46,278.68 212.46,292.07" fill="#D0CECA" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="212.46,258.07 230.3,268.38 212.46,278.68 194.62,268.38" fill="#FAF9F8" stroke="#C2C0BC" stroke-width="0.4" stroke-linejoin="round" />
      </g>
      <g :style="columnStyles[3]" class="transition-transform duration-75">
        <polygon points="257.84,292.88 253.69,281.88 235.85,292.18 235.85,305.57" fill="#DFDEDC" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="213.85,292.88 218.01,281.88 235.85,292.18 235.85,305.57" fill="#D0CECA" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="235.85,271.57 253.69,281.88 235.85,292.18 218.01,281.88" fill="#FAF9F8" stroke="#C2C0BC" stroke-width="0.4" stroke-linejoin="round" />
      </g>
      <g :style="columnStyles[4]" class="transition-transform duration-75">
        <polygon points="281.23,306.38 277.07,295.38 259.23,305.68 259.23,319.08" fill="#DFDEDC" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="237.23,306.38 241.39,295.38 259.23,305.68 259.23,319.08" fill="#D0CECA" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="259.23,285.07 277.07,295.38 259.23,305.68 241.39,295.38" fill="#FAF9F8" stroke="#C2C0BC" stroke-width="0.4" stroke-linejoin="round" />
      </g>
      <g :style="columnStyles[5]" class="transition-transform duration-75">
        <polygon points="304.61,319.88 300.45,308.88 282.61,319.18 282.61,332.58" fill="#DFDEDC" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="260.61,319.88 264.77,308.88 282.61,319.18 282.61,332.58" fill="#D0CECA" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="282.61,298.58 300.45,308.88 282.61,319.18 264.77,308.88" fill="#FAF9F8" stroke="#C2C0BC" stroke-width="0.4" stroke-linejoin="round" />
      </g>
      <g :style="columnStyles[6]" class="transition-transform duration-75">
        <polygon points="327.99,333.38 323.83,322.38 305.99,332.68 305.99,346.08" fill="#DFDEDC" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="284,333.38 288.15,322.38 305.99,332.68 305.99,346.08" fill="#D0CECA" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="305.99,312.08 323.83,322.38 305.99,332.68 288.15,322.38" fill="#FAF9F8" stroke="#C2C0BC" stroke-width="0.4" stroke-linejoin="round" />
      </g>
      <g :style="columnStyles[7]" class="transition-transform duration-75">
        <polygon points="351.37,346.88 347.22,335.88 329.38,346.18 329.38,359.58" fill="#DFDEDC" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="307.38,346.88 311.54,335.88 329.38,346.18 329.38,359.58" fill="#D0CECA" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="329.38,325.58 347.22,335.88 329.38,346.18 311.54,335.88" fill="#FAF9F8" stroke="#C2C0BC" stroke-width="0.4" stroke-linejoin="round" />
      </g>
      <g :style="columnStyles[8]" class="transition-transform duration-75">
        <polygon points="374.76,360.38 370.6,349.38 352.76,359.68 352.76,373.08" fill="#DFDEDC" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="330.76,360.38 334.92,349.38 352.76,359.68 352.76,373.08" fill="#D0CECA" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="352.76,339.08 370.6,349.38 352.76,359.68 334.92,349.38" fill="#FAF9F8" stroke="#C2C0BC" stroke-width="0.4" stroke-linejoin="round" />
      </g>
      <g :style="columnStyles[9]" class="transition-transform duration-75">
        <polygon points="398.14,373.88 393.98,362.88 376.14,373.18 376.14,386.57" fill="#DFDEDC" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="354.14,373.88 358.3,362.88 376.14,373.18 376.14,386.57" fill="#D0CECA" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="376.14,352.58 393.98,362.88 376.14,373.18 358.3,362.88" fill="#FAF9F8" stroke="#C2C0BC" stroke-width="0.4" stroke-linejoin="round" />
      </g>
      <g :style="columnStyles[10]" class="transition-transform duration-75">
        <polygon points="421.52,387.38 417.36,376.38 399.52,386.68 399.52,400.07" fill="#DFDEDC" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="377.53,387.38 381.68,376.38 399.52,386.68 399.52,400.07" fill="#D0CECA" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="399.52,366.07 417.36,376.38 399.52,386.68 381.68,376.38" fill="#FAF9F8" stroke="#C2C0BC" stroke-width="0.4" stroke-linejoin="round" />
      </g>
      <g :style="columnStyles[11]" class="transition-transform duration-75">
        <polygon points="444.9,400.88 440.75,389.88 422.91,400.18 422.91,413.57" fill="#DFDEDC" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="400.91,400.88 405.07,389.88 422.91,400.18 422.91,413.57" fill="#D0CECA" stroke="#C2C0BC" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="422.91,379.57 440.75,389.88 422.91,400.18 405.07,389.88" fill="#FAF9F8" stroke="#C2C0BC" stroke-width="0.4" stroke-linejoin="round" />
      </g>
      <g :style="columnStyles[13]" class="transition-transform duration-75">
        <polygon points="485.82,424.5 481.67,413.5 463.83,423.8 463.83,437.2" fill="#D4D3D0" stroke="#B8B6B2" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="424.29,414.38 428.45,403.38 463.83,423.8 463.83,437.2" fill="#C4C2BF" stroke="#B8B6B2" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="446.29,393.07 481.67,413.5 463.83,423.8 428.45,403.38" fill="#EBEAE8" stroke="#B8B6B2" stroke-width="0.4" stroke-linejoin="round" />
      </g>
      <g :style="columnStyles[14]" class="transition-transform duration-75">
        <polygon points="509.21,438 505.05,427 487.21,437.3 487.21,450.7" fill="#D4D3D0" stroke="#B8B6B2" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="465.21,438 469.37,427 487.21,437.3 487.21,450.7" fill="#C4C2BF" stroke="#B8B6B2" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="487.21,416.7 505.05,427 487.21,437.3 469.37,427" fill="#EBEAE8" stroke="#B8B6B2" stroke-width="0.4" stroke-linejoin="round" />
      </g>
      <g :style="columnStyles[15]" class="transition-transform duration-75">
        <polygon points="532.59,451.5 528.43,440.5 510.59,450.8 510.59,464.2" fill="#D4D3D0" stroke="#B8B6B2" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="488.6,451.5 492.75,440.5 510.59,450.8 510.59,464.2" fill="#C4C2BF" stroke="#B8B6B2" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="510.59,430.2 528.43,440.5 510.59,450.8 492.75,440.5" fill="#EBEAE8" stroke="#B8B6B2" stroke-width="0.4" stroke-linejoin="round" />
      </g>
      <g :style="columnStyles[0]" class="transition-transform duration-75">
        <polygon points="164.31,265.88 160.16,254.88 142.31,265.18 142.31,278.57" fill="#D4D3D0" stroke="#B8B6B2" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="114.47,262.5 118.63,251.5 142.31,265.18 142.31,278.57" fill="#C4C2BF" stroke="#B8B6B2" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="136.47,241.2 160.16,254.88 142.31,265.18 118.63,251.5" fill="#EBEAE8" stroke="#B8B6B2" stroke-width="0.4" stroke-linejoin="round" />
      </g>
      <g :style="columnStyles[1]" class="transition-transform duration-75">
        <polygon points="193.54,282.75 189.38,271.75 171.54,282.05 171.54,295.45" fill="#D4D3D0" stroke="#B8B6B2" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="143.7,279.38 147.86,268.38 171.54,282.05 171.54,295.45" fill="#C4C2BF" stroke="#B8B6B2" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="165.7,258.07 189.38,271.75 171.54,282.05 147.86,268.38" fill="#EBEAE8" stroke="#B8B6B2" stroke-width="0.4" stroke-linejoin="round" />
      </g>
      <g :style="columnStyles[3]" class="transition-transform duration-75">
        <polygon points="222.77,299.63 218.61,288.63 200.77,298.93 200.77,312.33" fill="#D4D3D0" stroke="#B8B6B2" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="172.93,296.25 177.09,285.25 200.77,298.93 200.77,312.33" fill="#C4C2BF" stroke="#B8B6B2" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="194.93,274.95 218.61,288.63 200.77,298.93 177.09,285.25" fill="#EBEAE8" stroke="#B8B6B2" stroke-width="0.4" stroke-linejoin="round" />
      </g>
      <g :style="columnStyles[6]" class="transition-transform duration-75">
        <polygon points="368.91,384 364.75,373 346.91,383.3 346.91,396.7" fill="#D4D3D0" stroke="#B8B6B2" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="202.16,313.13 206.31,302.13 346.91,383.3 346.91,396.7" fill="#C4C2BF" stroke="#B8B6B2" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="224.15,291.82 364.75,373 346.91,383.3 206.31,302.13" fill="#EBEAE8" stroke="#B8B6B2" stroke-width="0.4" stroke-linejoin="round" />
      </g>
      <g :style="columnStyles[10]" class="transition-transform duration-75">
        <polygon points="392.29,397.5 388.14,386.5 370.3,396.8 370.3,410.2" fill="#D4D3D0" stroke="#B8B6B2" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="348.3,397.5 352.46,386.5 370.3,396.8 370.3,410.2" fill="#C4C2BF" stroke="#B8B6B2" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="370.3,376.2 388.14,386.5 370.3,396.8 352.46,386.5" fill="#EBEAE8" stroke="#B8B6B2" stroke-width="0.4" stroke-linejoin="round" />
      </g>
      <g :style="columnStyles[11]" class="transition-transform duration-75">
        <polygon points="415.68,411 411.52,400 393.68,410.3 393.68,423.7" fill="#D4D3D0" stroke="#B8B6B2" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="371.68,411 375.84,400 393.68,410.3 393.68,423.7" fill="#C4C2BF" stroke="#B8B6B2" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="393.68,389.7 411.52,400 393.68,410.3 375.84,400" fill="#EBEAE8" stroke="#B8B6B2" stroke-width="0.4" stroke-linejoin="round" />
      </g>
      <g :style="columnStyles[12]" class="transition-transform duration-75">
        <polygon points="439.06,424.5 434.9,413.5 417.06,423.8 417.06,437.2" fill="#D4D3D0" stroke="#B8B6B2" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="395.06,424.5 399.22,413.5 417.06,423.8 417.06,437.2" fill="#C4C2BF" stroke="#B8B6B2" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="417.06,403.2 434.9,413.5 417.06,423.8 399.22,413.5" fill="#EBEAE8" stroke="#B8B6B2" stroke-width="0.4" stroke-linejoin="round" />
      </g>
      <g :style="columnStyles[13]" class="transition-transform duration-75">
        <polygon points="462.44,438 458.28,427 440.44,437.3 440.44,450.7" fill="#D4D3D0" stroke="#B8B6B2" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="418.45,438 422.6,427 440.44,437.3 440.44,450.7" fill="#C4C2BF" stroke="#B8B6B2" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="440.44,416.7 458.28,427 440.44,437.3 422.6,427" fill="#EBEAE8" stroke="#B8B6B2" stroke-width="0.4" stroke-linejoin="round" />
      </g>
      <g :style="columnStyles[14]" class="transition-transform duration-75">
        <polygon points="485.82,451.5 481.67,440.5 463.83,450.8 463.83,464.2" fill="#D4D3D0" stroke="#B8B6B2" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="441.83,451.5 445.99,440.5 463.83,450.8 463.83,464.2" fill="#C4C2BF" stroke="#B8B6B2" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="463.83,430.2 481.67,440.5 463.83,450.8 445.99,440.5" fill="#EBEAE8" stroke="#B8B6B2" stroke-width="0.4" stroke-linejoin="round" />
      </g>
      <g :style="columnStyles[15]" class="transition-transform duration-75">
        <polygon points="509.21,465 505.05,454 487.21,464.3 487.21,477.7" fill="#D4D3D0" stroke="#B8B6B2" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="465.21,465 469.37,454 487.21,464.3 487.21,477.7" fill="#C4C2BF" stroke="#B8B6B2" stroke-width="0.35" stroke-linejoin="round" />
        <polygon points="487.21,443.7 505.05,454 487.21,464.3 469.37,454" fill="#EBEAE8" stroke="#B8B6B2" stroke-width="0.4" stroke-linejoin="round" />
      </g>
      </g>
    </svg>
  </div>
</template>

<script setup>
import { ref, computed, watch, onMounted, onUnmounted } from 'vue';

const props = defineProps({
  // Assembly progress from 0 (exploded) to 1 (fully assembled)
  progress: {
    type: Number,
    default: 0
  },
  // If true, bypass animation and display fully assembled
  reducedMotion: {
    type: Boolean,
    default: false
  }
});

// Clamp helper
const clamp = (val, min = 0, max = 1) => Math.min(max, Math.max(min, val));

// Continuous left-to-right traveling wave state (runs when assembled & motion allowed)
const WAVE_INTERVAL = 2500; // ms between wave initiations
const PULSE_DURATION = 620; // ms for one column to rise and lower
const PROPAGATION_SPAN = 880; // ms for wave front to travel from col 0 to col 15
const WAVE_AMPLITUDE = 20; // px upward lift

const waveCycleTime = ref(0);
let waveRaf = null;
let waveOriginTime = null;

const shouldRunWave = computed(() => !props.reducedMotion && props.progress >= 0.92);

const stopWaveLoop = () => {
  if (waveRaf !== null) {
    cancelAnimationFrame(waveRaf);
    waveRaf = null;
  }
  waveOriginTime = null;
  waveCycleTime.value = 0;
};

const startWaveLoop = () => {
  if (waveRaf !== null || !shouldRunWave.value) return;
  waveOriginTime = performance.now();

  const tick = (now) => {
    if (!shouldRunWave.value) {
      stopWaveLoop();
      return;
    }
    waveCycleTime.value = (now - waveOriginTime) % WAVE_INTERVAL;
    waveRaf = requestAnimationFrame(tick);
  };

  waveRaf = requestAnimationFrame(tick);
};

watch(shouldRunWave, (active) => {
  if (active) {
    startWaveLoop();
  } else {
    stopWaveLoop();
  }
});

onMounted(() => {
  if (shouldRunWave.value) {
    startWaveLoop();
  }
});

onUnmounted(() => {
  stopWaveLoop();
});

// Base mechanical component translations (PCB, Plate, Switches assemble first)
// Timeline across progress [0 -> 1]:
// PCB docks: 0.00 -> 0.45
// Plate docks: 0.05 -> 0.50
// Switches dock: 0.10 -> 0.55
const pcbStyle = computed(() => {
  if (props.reducedMotion) return { transform: 'translate3d(0, 0, 0)' };
  const p = clamp(props.progress / 0.45);
  const ease = p * (2 - p);
  const dy = -30 * (1 - ease);
  return {
    transform: `translate3d(0, ${dy.toFixed(2)}px, 0)`,
    willChange: 'transform'
  };
});

const plateStyle = computed(() => {
  if (props.reducedMotion) return { transform: 'translate3d(0, 0, 0)' };
  const p = clamp((props.progress - 0.05) / 0.45);
  const ease = p * (2 - p);
  const dy = -70 * (1 - ease);
  return {
    transform: `translate3d(0, ${dy.toFixed(2)}px, 0)`,
    willChange: 'transform'
  };
});

const switchesStyle = computed(() => {
  if (props.reducedMotion) return { transform: 'translate3d(0, 0, 0)' };
  const p = clamp((props.progress - 0.10) / 0.45);
  const ease = p * (2 - p);
  const dy = -115 * (1 - ease);
  return {
    transform: `translate3d(0, ${dy.toFixed(2)}px, 0)`,
    willChange: 'transform'
  };
});

const caseStyle = computed(() => {
  return {
    transform: 'translate3d(0, 0, 0)',
    willChange: 'transform'
  };
});

// KEYCAPS WAVE ASSEMBLY (Left to Right) + CONTINUOUS TRAVELING WAVE
// Wave window: starts after switches begin seating at 0.30 and finishes at 1.00
// Each column i in [0..15] starts at tStart(i) and finishes over duration delta
const columnStyles = computed(() => {
  if (props.reducedMotion) {
    return Array.from({ length: 16 }, () => ({ transform: 'translate3d(0, 0, 0)' }));
  }

  const P = props.progress;
  const waveStart = 0.30;
  const waveEnd = 1.00;
  const waveRange = waveEnd - waveStart; // 0.70
  const delta = 0.28; // width of individual column drop window

  // Smoothly blend in the continuous traveling wave only near/at full assembly
  const waveWeight = clamp((P - 0.92) / 0.08);
  const cycleTime = waveCycleTime.value;

  return Array.from({ length: 16 }, (_, i) => {
    const colNorm = i / 15; // 0 (left) to 1 (right)
    const tStart = waveStart + colNorm * (waveRange - delta);
    const localP = clamp((P - tStart) / delta);

    // Smooth mechanical ease-out for assembly
    const ease = localP * (2 - localP);
    const assemblyDy = -165 * (1 - ease);

    // Continuous traveling wave (only active when waveWeight > 0)
    let waveDy = 0;
    if (waveWeight > 0) {
      const colWaveStart = colNorm * PROPAGATION_SPAN;
      const localWaveTime = cycleTime - colWaveStart;
      if (localWaveTime >= 0 && localWaveTime <= PULSE_DURATION) {
        const u = localWaveTime / PULSE_DURATION;
        const lift = Math.pow(Math.sin(Math.PI * u), 2);
        waveDy = -WAVE_AMPLITUDE * lift * waveWeight;
      }
    }

    const totalDy = assemblyDy + waveDy;

    return {
      transform: `translate3d(0, ${totalDy.toFixed(2)}px, 0)`,
      willChange: 'transform'
    };
  });
});
</script>
