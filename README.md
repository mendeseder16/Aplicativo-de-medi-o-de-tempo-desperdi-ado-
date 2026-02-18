# Aplicativo-de-medi-o-de-tempo-desperdi-ado-
App tempo desperdiçado 


<?php
// Lógica simples de processamento
$custo_total = 0;
$tempo_formatado = "";

if ($_SERVER['REQUEST_METHOD'] === 'POST' && isset($_POST['segundos'])) {
    $segundos = intval($_POST['segundos']);
    $valor_hora = floatval($_POST['valor_hora']);
    
    // Cálculo do prejuízo: (segundos / 3600 segundos em uma hora) * valor da hora
    $custo_total = ($segundos / 3600) * $valor_hora;
    
    $minutos = floor($segundos / 60);
    $resto_segundos = $segundos % 60;
    $tempo_formatado = "{$minutos}m {$resto_segundos}s";
}
?>

<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <title>WasteWatch PHP - Cronômetro de Produtividade</title>
    <style>
        body { font-family: sans-serif; background: #f4f4f9; display: flex; justify-content: center; padding: 50px; }
        .card { background: white; padding: 30px; border-radius: 12px; shadow: 0 4px 6px rgba(0,0,0,0.1); width: 400px; text-align: center; }
        .timer { font-size: 3rem; margin: 20px 0; color: #e74c3c; font-weight: bold; }
        button { padding: 10px 20px; cursor: pointer; border: none; border-radius: 5px; font-weight: bold; }
        .start { background: #2ecc71; color: white; }
        .stop { background: #e74c3c; color: white; }
        input { width: 80%; padding: 8px; margin-bottom: 15px; border: 1px solid #ddd; border-radius: 4px; }
    </style>
</head>
<body>

<div class="card">
    <h2>🗑️ WasteWatch PHP</h2>
    <p>Quanto custa sua distração?</p>
    
    <label>Seu Valor/Hora (R$):</label><br>
    <input type="number" id="valor_hora_input" value="50.00" step="0.01">

    <div class="timer" id="display">00:00:00</div>

    <button id="btnStart" class="start" onclick="toggleTimer()">Iniciar Distração</button>

    <form id="formFinal" method="POST" style="display:none; margin-top: 20px;">
        <input type="hidden" name="segundos" id="inputSegundos">
        <input type="hidden" name="valor_hora" id="inputValorHora">
        <button type="submit" class="stop">Registrar Prejuízo no Banco</button>
    </form>

    <?php if ($custo_total > 0): ?>
        <div style="margin-top: 25px; padding: 15px; background: #ffeaea; border-radius: 8px;">
            <strong>Resultado da última sessão:</strong><br>
            Tempo: <?php echo $tempo_formatado; ?><br>
            <span style="color: red; font-size: 1.2rem;">Prejuízo: R$ <?php echo number_format($custo_total, 2, ',', '.'); ?></span>
        </div>
    <?php endif; ?>
</div>

<script>
    let timer;
    let seconds = 0;
    let isRunning = false;

    function toggleTimer() {
        if (!isRunning) {
            isRunning = true;
            document.getElementById('btnStart').innerText = "Parar Agora";
            document.getElementById('btnStart').className = "stop";
            timer = setInterval(() => {
                seconds++;
                updateDisplay();
            }, 1000);
        } else {
            stopTimer();
        }
    }

    function stopTimer() {
        clearInterval(timer);
        isRunning = false;
        document.getElementById('inputSegundos').value = seconds;
        document.getElementById('inputValorHora').value = document.getElementById('valor_hora_input').value;
        document.getElementById('btnStart').style.display = "none";
        document.getElementById('formFinal').style.display = "block";
    }

    function updateDisplay() {
        const h = Math.floor(seconds / 3600).toString().padStart(2, '0');
        const m = Math.floor((seconds % 3600) / 60).toString().padStart(2, '0');
        const s = (seconds % 60).toString().padStart(2, '0');
        document.getElementById('display').innerText = `${h}:${m}:${s}`;
    }
</script>

</body>
</html>
