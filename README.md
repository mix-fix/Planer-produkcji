<?php
// production_planner.php

if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $norma = isset($_POST['norma']) ? (int)$_POST['norma'] : 0;
    $orders = $_POST['orders'] ?? [];
    $startTable = isset($_POST['start_table']) ? trim($_POST['start_table']) : '';

    // Przetwarzamy zamówienia
    $parsedOrders = [];
    foreach ($orders as $o) {
        if (!isset($o['type'], $o['date'], $o['qty'])) continue;
        $type = $o['type'];
        $date = $o['date'];
        $qty = (int)$o['qty'];
        if ($qty > 0) {
            $parsedOrders[] = [
                'type' => $type,
                'date' => $date,
                'qty'  => $qty
            ];
        }
    }

    // Lista desek (nie zmieniamy)
    $boards = [
        ['num'=>1,  'sides'=>[['type'=>'RS','table'=>'R31B'], ['type'=>'LB','table'=>'82']]],
        ['num'=>2,  'sides'=>[['type'=>'LS','table'=>'59'],  ['type'=>'LB','table'=>'81']]],
        ['num'=>3,  'sides'=>[['type'=>'RB','table'=>'R22S'],['type'=>'LB','table'=>'80']]],
        ['num'=>4,  'sides'=>[['type'=>'LS','table'=>'58'],  ['type'=>'LB','table'=>'79']]],
        ['num'=>5,  'sides'=>[['type'=>'RS','table'=>'R28B'],['type'=>'LS','table'=>'78']]],
        ['num'=>6,  'sides'=>[['type'=>'LS','table'=>'57'],  ['type'=>'LB','table'=>'77']]],
        ['num'=>7,  'sides'=>[['type'=>'RB','table'=>'R23S'],['type'=>'LB','table'=>'76']]],
        ['num'=>8,  'sides'=>[['type'=>'LS','table'=>'56'],  ['type'=>'LB','table'=>'75']]],
        ['num'=>9,  'sides'=>[['type'=>'RS','table'=>'R33B'],['type'=>'LB','table'=>'74']]],
        ['num'=>10, 'sides'=>[['type'=>'LS','table'=>'55'],  ['type'=>'LB','table'=>'73']]],
        ['num'=>11, 'sides'=>[['type'=>'RB','table'=>'R26S'],['type'=>'LS','table'=>'93']]],
        ['num'=>12, 'sides'=>[['type'=>'LS','table'=>'53'],  ['type'=>'LB','table'=>'54']]],
        ['num'=>13, 'sides'=>[['type'=>'LS','table'=>'94'],  ['type'=>'RB','table'=>'R27S']]],
        ['num'=>14, 'sides'=>[['type'=>'LB','table'=>'70'],  ['type'=>'LS','table'=>'52']]],
        ['num'=>15, 'sides'=>[['type'=>'LB','table'=>'69'],  ['type'=>'RS','table'=>'R35B']]],
        ['num'=>16, 'sides'=>[['type'=>'LB','table'=>'68'],  ['type'=>'LS','table'=>'91']]],
        ['num'=>17, 'sides'=>[['type'=>'LB','table'=>'67'],  ['type'=>'RS','table'=>'R32B']]],
        ['num'=>18, 'sides'=>[['type'=>'RB','table'=>'R25S'],['type'=>'LS','table'=>'51']]],
        ['num'=>19, 'sides'=>[['type'=>'LS','table'=>'92'],  ['type'=>'RS','table'=>'R21S']]],
        ['num'=>20, 'sides'=>[['type'=>'LB','table'=>'65'],  ['type'=>'LS','table'=>'50']]],
        ['num'=>21, 'sides'=>[['type'=>'LB','table'=>'64'],  ['type'=>'RS','table'=>'R29B']]],
        ['num'=>22, 'sides'=>[['type'=>'LB','table'=>'85'],  ['type'=>'LS','table'=>'61']]],
        ['num'=>23, 'sides'=>[['type'=>'LB','table'=>'84'],  ['type'=>'LS','table'=>'90']]],
        ['num'=>24, 'sides'=>[['type'=>'LB','table'=>'83'],  ['type'=>'LS','table'=>'60']]],
    ];

    // Szukamy indeksu startowego
    $start_idx = 0;
    foreach ($boards as $i=>$b) {
        foreach ($b['sides'] as $s) {
            if (strcasecmp($s['table'], $startTable) === 0) {
                $start_idx = $i;
                break 2;
            }
        }
    }

    // Sortujemy zamówienia wg daty
    usort($parsedOrders, fn($a,$b)=>strcmp($a['date'],$b['date']));

    $produced = 0;
    $results = [];
    $totals = ['LS'=>0,'LB'=>0,'RS'=>0,'RB'=>0];
    $idx = $start_idx;

    while ($produced < $norma && count($parsedOrders)>0) {
        $board = $boards[$idx];
        $choice = null;
        $order_key = null;
        foreach ($parsedOrders as $key=>$order) {
            foreach ($board['sides'] as $side) {
                if ($side['type'] === $order['type'] && $order['qty'] > 0) {
                    $choice = $side;
                    $order_key = $key;
                    break 2;
                }
            }
        }

        if ($choice && $order_key !== null) {
            $parsedOrders[$order_key]['qty'] -= 1;
            $results[] = [
                'board_num'=>$board['num'],
                'tables'=>$board['sides'][0]['table'].'/'.$board['sides'][1]['table'],
                'type'=>$choice['type'],
                'date'=>$parsedOrders[$order_key]['date'],
                'qty'=>1
            ];
            $totals[$choice['type']]++;
            $produced++;
            if ($parsedOrders[$order_key]['qty'] <= 0) unset($parsedOrders[$order_key]);
            $parsedOrders = array_values($parsedOrders);
        }

        $idx = ($idx + 1) % count($boards);
    }
}
?>

<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8">
    <title>Planer produkcji</title>
    <style>
        body { font-family: sans-serif; }
        .order-block { margin-bottom: 10px; }
        table, td, th { border: 1px solid black; border-collapse: collapse; padding: 4px; }
    </style>
</head>
<body>
<h2>Planer produkcji</h2>
<form method="post">
    Norma na zmianę:
    <input type="number" name="norma" value="<?= htmlspecialchars($norma ?? '') ?>" required><br><br>

    <div id="orders">
        <?php if (!empty($orders)): ?>
            <?php foreach ($orders as $i => $order): ?>
                <div class="order-block" id="order-<?= $i ?>">
                    Typ:
                    <select name="orders[<?= $i ?>][type]">
                        <option value="LS" <?= ($order['type'] ?? '')=='LS' ? 'selected' : '' ?>>LS</option>
                        <option value="LB" <?= ($order['type'] ?? '')=='LB' ? 'selected' : '' ?>>LB</option>
                        <option value="RS" <?= ($order['type'] ?? '')=='RS' ? 'selected' : '' ?>>RS</option>
                        <option value="RB" <?= ($order['type'] ?? '')=='RB' ? 'selected' : '' ?>>RB</option>
                    </select>
                    Data:
                    <input type="date" name="orders[<?= $i ?>][date]" value="<?= htmlspecialchars($order['date'] ?? '') ?>">
                    Ilość:
                    <input type="number" name="orders[<?= $i ?>][qty]" min="0" value="<?= htmlspecialchars($order['qty'] ?? '') ?>">
                    <button type="button" onclick="removeOrder('order-<?= $i ?>')">Usuń</button>
                </div>
            <?php endforeach; ?>
        <?php else: ?>
            <div class="order-block" id="order-0">
                Typ:
                <select name="orders[0][type]">
                    <option>LS</option><option>LB</option><option>RS</option><option>RB</option>
                </select>
                Data: <input type="date" name="orders[0][date]">
                Ilość: <input type="number" name="orders[0][qty]" min="0">
                <button type="button" onclick="removeOrder('order-0')">Usuń</button>
            </div>
        <?php endif; ?>
    </div>

    <button type="button" onclick="addOrder()">Dodaj zamówienie</button><br><br>

    Stół startowy:
    <input type="text" name="start_table" value="<?= htmlspecialchars($startTable ?? '') ?>" required><br><br>

    <button type="submit">Oblicz</button>
</form>

<?php if (!empty($results)): ?>
<h3>Wynik</h3>
<table>
<tr><th>Nr deski</th><th>Stoły (strony)</th><th>Typ</th><th>Data</th><th>Wykonano</th></tr>
<?php foreach ($results as $r): ?>
<tr>
    <td><?= htmlspecialchars($r['board_num']) ?></td>
    <td><?= htmlspecialchars($r['tables']) ?></td>
    <td><?= htmlspecialchars($r['type']) ?></td>
    <td><?= htmlspecialchars($r['date']) ?></td>
    <td><?= htmlspecialchars($r['qty']) ?></td>
</tr>
<?php endforeach; ?>
</table>
<p>Podsumowanie — LS: <?= $totals['LS'] ?>, LB: <?= $totals['LB'] ?>, RS: <?= $totals['RS'] ?>, RB: <?= $totals['RB'] ?>. Norma pozostała: <?= $norma - $produced ?>.</p>
<?php endif; ?>

<script>
let orderCount = <?= isset($orders) ? count($orders) : 1 ?>;

function addOrder() {
    const div = document.createElement('div');
    div.className = 'order-block';
    div.id = 'order-' + orderCount;
    div.innerHTML = `
        Typ:
        <select name="orders[${orderCount}][type]">
            <option>LS</option><option>LB</option><option>RS</option><option>RB</option>
        </select>
        Data: <input type="date" name="orders[${orderCount}][date]">
        Ilość: <input type="number" name="orders[${orderCount}][qty]" min="0">
        <button type="button" onclick="removeOrder('order-${orderCount}')">Usuń</button>
    `;
    document.getElementById('orders').appendChild(div);
    orderCount++;
}

function removeOrder(id) {
    const el = document.getElementById(id);
    if (el) el.remove();
}
</script>
</body>
</html>