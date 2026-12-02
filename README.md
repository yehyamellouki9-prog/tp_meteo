<?php
$villes = [
    ["name" => "Montpellier", "weather" => "ensoleillé", "min_temp" => 1, "max_temp" => 6],
    ["name" => "Paris", "weather" => "nuageux", "min_temp" => 3, "max_temp" => 8],
    ["name" => "Lyon", "weather" => "pluie", "min_temp" => 2, "max_temp" => 7],
    ["name" => "Marseille", "weather" => "ensoleillé", "min_temp" => 6, "max_temp" => 13],
    ["name" => "Lille", "weather" => "neige", "min_temp" => -3, "max_temp" => 1],
    ["name" => "Bordeaux", "weather" => "pluie", "min_temp" => 5, "max_temp" => 11],
];

$villeChoisie = null;
if (isset($_POST["ville"]) && isset($villes[$_POST["ville"]])) {
    $villeChoisie = $villes[$_POST["ville"]];
}
?>
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>TP Météo</title>
</head>
<body>
    <h1>TP Météo</h1>

    <form method="post" action="index.php">
        <label for="ville">Choisissez une ville :</label>
        <select name="ville" id="ville">
            <?php foreach ($villes as $index => $ville): ?>
                <option value="<?= $index ?>" <?= (isset($_POST["ville"]) && $_POST["ville"] == $index) ? "selected" : "" ?>>
                    <?= htmlspecialchars($ville["name"]) ?>
                </option>
            <?php endforeach; ?>
        </select>
        <button type="submit">Valider</button>
    </form>

    <?php if ($villeChoisie !== null): ?>
        <h2><?= htmlspecialchars($villeChoisie["name"]) ?></h2>
        <h3><?= htmlspecialchars(ucfirst($villeChoisie["weather"])) ?></h3>
        <p>Température mini: <?= $villeChoisie["min_temp"] ?>° - Température max: <?= $villeChoisie["max_temp"] ?>°</p>
    <?php endif; ?>
</body>
</html>
