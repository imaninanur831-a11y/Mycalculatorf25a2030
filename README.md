<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Simple Integration Calculator</title>
    <style>
        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
            margin: 0;
            padding: 20px;
            background-color: #f5f7fb;
            color: #333;
            display: flex;
            flex-direction: row;
            height: 100vh;
            box-sizing: border-box;
        }

        #sidebar {
            width: 350px;
            background: white;
            padding: 25px;
            border-radius: 12px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.05);
            display: flex;
            flex-direction: column;
            gap: 20px;
            overflow-y: auto;
            margin-right: 20px;
        }

        #canvas-container {
            flex-grow: 1;
            background: white;
            border-radius: 12px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.05);
            position: relative;
            overflow: hidden;
        }

        canvas {
            display: block;
            width: 100%;
            height: 100%;
        }

        h2 {
            margin-top: 0;
            color: #1a1a1a;
            font-size: 1.4rem;
            border-bottom: 2px solid #eaeaea;
            padding-bottom: 10px;
        }

        .input-group {
            display: flex;
            flex-direction: column;
            gap: 6px;
        }

        label {
            font-weight: 600;
            font-size: 0.9rem;
            color: #555;
        }

        input, select {
            padding: 10px;
            border: 1px solid #ccc;
            border-radius: 6px;
            font-size: 1rem;
            outline: none;
            transition: border-color 0.2s;
        }

        input:focus, select:focus {
            border-color: #3b82f6;
        }

        .row {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 15px;
        }

        .error {
            color: #dc2626;
            font-size: 0.85rem;
            margin-top: 4px;
            display: none;
        }

        #results {
            margin-top: auto;
            background: #f8fafc;
            padding: 15px;
            border-radius: 8px;
            border-left: 4px solid #3b82f6;
        }

        .result-item {
            display: flex;
            justify-content: space-between;
            margin-bottom: 8px;
            font-size: 0.95rem;
        }
        .result-item:last-child {
            margin-bottom: 0;
        }
        .result-value {
            font-weight: bold;
            color: #1e293b;
        }
    </style>
</head>
<body>

    <div id="sidebar">
        <h2>Integration Controls</h2>
        
        <div class="input-group">
            <label for="fx">Function f(x)</label>
            <input type="text" id="fx" value="x^2 - 2*x + 1" placeholder="e.g., sin(x), x^2, Math.exp(x)">
            <div id="error-msg" class="error">Invalid expression</div>
        </div>

        <div class="row">
            <div class="input-group">
                <label for="bound-a">Lower Bound (a)</label>
                <input type="number" id="bound-a" value="0" step="0.1">
            </div>
            <div class="input-group">
                <label for="bound-b">Upper Bound (b)</label>
                <input type="number" id="bound-b" value="3" step="0.1">
            </div>
        </div>

        <div class="input-group">
            <label for="intervals">Intervals (n): <span id="n-val">20</span></label>
            <input type="range" id="intervals" min="1" max="100" value="20">
        </div>

        <div class="input-group">
            <label for="type">Riemann Sum Type</label>
            <select id="type">
                <option value="left">Left Riemann Sum</option>
                <option value="right">Right Riemann Sum</option>
                <option value="midpoint" selected>Midpoint Riemann Sum</option>
                <option value="trapezoid">Trapezoidal Rule</option>
            </select>
        </div>

        <div id="results">
            <div class="result-item">
                <span>Calculated Sum:</span>
                <span id="sum-result" class="result-value">0.000</span>
            </div>
            <div class="result-item">
                <span>Δx (Width):</span>
                <span id="dx-result" class="result-value">0.000</span>
            </div>
        </div>
    </div>

    <div id="canvas-container">
        <canvas id="graphCanvas"></canvas>
    </div>

    <script>
        const canvas = document.getElementById('graphCanvas');
        const ctx = canvas.getContext('2d');
        
        // UI Elements
        const fxInput = document.getElementById('fx');
        const boundAInput = document.getElementById('bound-a');
        const boundBInput = document.getElementById('bound-b');
        const intervalsInput = document.getElementById('intervals');
        const nValLabel = document.getElementById('n-val');
        const typeSelect = document.getElementById('type');
        const errorMsg = document.getElementById('error-msg');
        const sumResult = document.getElementById('sum-result');
        const dxResult = document.getElementById('dx-result');

        // Graph view configurations
        let scaleX = 40; // pixels per unit
        let scaleY = 40; 
        let originX = 0; // Canvas coordinates for (0,0)
        let originY = 0;

        // Initialize Canvas Size
        function resizeCanvas() {
            canvas.width = canvas.parentElement.clientWidth;
            canvas.height = canvas.parentElement.clientHeight;
            originX = canvas.width / 3;  // position origin slightly to the left
            originY = canvas.height / 2; // center origin vertically
            draw();
        }
        window.addEventListener('resize', resizeCanvas);

        // Safely parse math expressions
        function parseFunction(str) {
            // Replace common notation into JavaScript Math functions
            let processed = str
                .replace(/sin/g, 'Math.sin')
                .replace(/cos/g, 'Math.cos')
                .replace(/tan/g, 'Math.tan')
                .replace(/exp/g, 'Math.exp')
                .replace(/ln/g, 'Math.log')
                .replace(/pi/g, 'Math.PI')
                .replace(/e/g, 'Math.E')
                .replace(/\^/g, '**'); // change x^2 to x**2

            return new Function('x', `try { return ${processed}; } catch(e) { return NaN; }`);
        }

        function draw() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            
            const fStr = fxInput.value;
            const a = parseFloat(boundAInput.value);
            const b = parseFloat(boundBInput.value);
            const n = parseInt(intervalsInput.value);
            const type = typeSelect.value;
            nValLabel.innerText = n;

            const f = parseFunction(fStr);

            // Verify if function evaluates cleanly
            if (isNaN(f(a))) {
                errorMsg.style.display = 'block';
                return;
            } else {
                errorMsg.style.display = 'none';
            }

            // Automatically recalibrate viewport scale depending on bounds to keep graph visible
            const widthBound = Math.abs(b - a) || 1;
            scaleX = canvas.width / (widthBound * 2.5);
            scaleY = scaleX; // keep aspect ratio square
            originX = canvas.width / 2 - ((a + b) / 2) * scaleX;

            drawGrid();
            drawFunction(f);
            
            if (!isNaN(a) && !isNaN(b) && a < b) {
                calculateAndDrawRiemann(f, a, b, n, type);
            }
        }

        function drawGrid() {
            ctx.strokeStyle = '#e2e8f0';
            ctx.lineWidth = 1;
            
            // Grid spacing dynamically scaled
            let step = 1;
            if (scaleX < 15) step = 5;
            if (scaleX > 80) step = 0.5;

            // Vertical lines
            let startX = Math.floor(-originX / scaleX / step) * step;
            let endX = Math.ceil((canvas.width - originX) / scaleX / step) * step;
            for (let x = startX; x <= endX; x += step) {
                let canvasX = originX + x * scaleX;
                ctx.beginPath();
                ctx.moveTo(canvasX, 0);
                ctx.lineTo(canvasX, canvas.height);
                ctx.stroke();
                
                // Labels
                if (x !== 0) {
                    ctx.fillStyle = '#94a3b8';
                    ctx.font = '10px Arial';
                    ctx.fillText(x.toFixed(1), canvasX + 2, originY - 5);
                }
            }

            // Horizontal lines
            let startY = Math.floor(-originY / scaleY / step) * step;
            let endY = Math.ceil((canvas.height - originY) / scaleY / step) * step;
            for (let y = startY; y <= endY; y += step) {
                let canvasY = originY - y * scaleY;
                ctx.beginPath();
                ctx.moveTo(0, canvasY);
                ctx.lineTo(canvas.width, canvasY);
                ctx.stroke();

                if (y !== 0) {
                    ctx.fillStyle = '#94a3b8';
                    ctx.font = '10px Arial';
                    ctx.fillText(y.toFixed(1), originX + 5, canvasY - 2);
                }
            }

            // Draw primary X & Y Axes
            ctx.strokeStyle = '#64748b';
            ctx.lineWidth = 2;
            
            // X Axis
            ctx.beginPath();
            ctx.moveTo(0, originY);
            ctx.lineTo(canvas.width, originY);
            ctx.stroke();

            // Y Axis
            ctx.beginPath();
            ctx.moveTo(originX, 0);
            ctx.lineTo(originX, canvas.height);
            ctx.stroke();
        }

        function drawFunction(f) {
            ctx.beginPath();
            ctx.strokeStyle = '#2563eb';
            ctx.lineWidth = 3;

            let started = false;
            for (let canvasX = 0; canvasX < canvas.width; canvasX++) {
                let x = (canvasX - originX) / scaleX;
                let y = f(x);

                if (isNaN(y) || !isFinite(y)) {
                    started = false;
                    continue;
                }

                let canvasY = originY - y * scaleY;

                if (!started) {
                    ctx.moveTo(canvasX, canvasY);
                    started = true;
                } else {
                    ctx.lineTo(canvasX, canvasY);
                }
            }
            ctx.stroke();
        }

        function calculateAndDrawRiemann(f, a, b, n, type) {
            const dx = (b - a) / n;
            dxResult.innerText = dx.toFixed(4);

            let totalSum = 0;

            ctx.fillStyle = 'rgba(59, 130, 246, 0.25)'; // Semitransparent fill blue
            ctx.strokeStyle = 'rgba(29, 78, 216, 0.6)'; // Darker blue outline
            ctx.lineWidth = 1.5;

            for (let i = 0; i < n; i++) {
                let xLeft = a + i * dx;
                let xRight = xLeft + dx;
                let xEval = xLeft; // Default Left

                if (type === 'right') xEval = xRight;
                else if (type === 'midpoint') xEval = xLeft + dx / 2;

                let yEval = f(xEval);
                
                // Accumulate Sum calculations
                if (type === 'trapezoid') {
                    let yLeft = f(xLeft);
                    let yRight = f(xRight);
                    totalSum += ((yLeft + yRight) / 2) * dx;

                    // Draw Trapezoid shape
                    ctx.beginPath();
                    ctx.moveTo(originX + xLeft * scaleX, originY);
                    ctx.lineTo(originX + xLeft * scaleX, originY - yLeft * scaleY);
                    ctx.lineTo(originX + xRight * scaleX, originY - yRight * scaleY);
                    ctx.lineTo(originX + xRight * scaleX, originY);
                    ctx.closePath();
                    ctx.fill();
                    ctx.stroke();
                } else {
                    totalSum += yEval * dx;

                    // Draw Rectangular shape
                    let cxLeft = originX + xLeft * scaleX;
                    let cyTop = originY - yEval * scaleY;
                    let cWidth = dx * scaleX;
                    let cHeight = yEval * scaleY;

                    ctx.beginPath();
                    ctx.rect(cxLeft, cyTop, cWidth, cHeight);
                    ctx.fill();
                    ctx.stroke();
                }
            }

            sumResult.innerText = totalSum.toFixed(5);

            // Draw visual vertical line boundaries at exact 'a' and 'b' points
            ctx.strokeStyle = '#dc2626';
            ctx.lineWidth = 1.5;
            ctx.setLineDash([4, 4]);
            
            ctx.beginPath();
            ctx.moveTo(originX + a * scaleX, 0);
            ctx.lineTo(originX + a * scaleX, canvas.height);
            ctx.moveTo(originX + b * scaleX, 0);
            ctx.lineTo(originX + b * scaleX, canvas.height);
            ctx.stroke();
            ctx.setLineDash([]); // Reset dash line
        }

        // Attach Real-time Change Listeners
        [fxInput, boundAInput, boundBInput, intervalsInput, typeSelect].forEach(element => {
            element.addEventListener('input', draw);
        });

        // Fire initial load
        resizeCanvas();
    </script>
</body>
</html>
