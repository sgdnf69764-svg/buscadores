# buscadores <!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Página de Buscadores</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }
        
        .container {
            text-align: center;
            background: white;
            padding: 50px;
            border-radius: 20px;
            box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
            max-width: 600px;
            width: 100%;
        }
        
        h1 {
            color: #333;
            margin-bottom: 10px;
            font-size: 2.5em;
        }
        
        .subtitle {
            color: #666;
            margin-bottom: 40px;
            font-size: 1.1em;
        }
        
        .buscadores {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
            gap: 20px;
            margin-bottom: 30px;
        }
        
        .buscador-btn {
            padding: 20px;
            border: none;
            border-radius: 10px;
            font-size: 1em;
            font-weight: bold;
            cursor: pointer;
            transition: transform 0.3s, box-shadow 0.3s;
            text-decoration: none;
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 10px;
            color: white;
        }
        
        .buscador-btn:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.2);
        }
        
        .buscador-btn.google {
            background: linear-gradient(135deg, #4285F4, #EA4335);
        }
        
        .buscador-btn.safari {
            background: linear-gradient(135deg, #666666, #333333);
        }
        
        .buscador-btn.bing {
            background: linear-gradient(135deg, #00A4EF, #7FBA00);
        }
        
        .buscador-btn.duckduckgo {
            background: linear-gradient(135deg, #DE5833, #FFBF2D);
        }
        
        .buscador-btn.yahoo {
            background: linear-gradient(135deg, #7B0099, #E60000);
        }
        
        .buscador-btn.ecosia {
            background: linear-gradient(135deg, #2D5016, #62D64B);
        }
        
        .icon {
            font-size: 2em;
        }
        
        .footer {
            color: #999;
            font-size: 0.9em;
            margin-top: 30px;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>🔍 Buscadores Web</h1>
        <p class="subtitle">Elige tu buscador favorito</p>
        
        <div class="buscadores">
            <a href="https://www.google.com" class="buscador-btn google" target="_blank">
                <span class="icon">🔵</span>
                <span>Google</span>
            </a>
            
            <a href="https://www.bing.com" class="buscador-btn bing" target="_blank">
                <span class="icon">🔷</span>
                <span>Bing</span>
            </a>
            
            <a href="https://duckduckgo.com" class="buscador-btn duckduckgo" target="_blank">
                <span class="icon">🦆</span>
                <span>DuckDuckGo</span>
            </a>
            
            <a href="https://search.yahoo.com" class="buscador-btn yahoo" target="_blank">
                <span class="icon">📁</span>
                <span>Yahoo</span>
            </a>
            
            <a href="https://www.ecosia.org" class="buscador-btn ecosia" target="_blank">
                <span class="icon">🌱</span>
                <span>Ecosia</span>
            </a>
            
            <a href="https://www.wikipedia.org" class="buscador-btn safari" target="_blank">
                <span class="icon">📖</span>
                <span>Wikipedia</span>
            </a>
        </div>
        
        <div class="footer">
            <p>Haz clic en cualquier buscador para abrir en una nueva pestaña</p>
        </div>
    </div>
</body>
</html>