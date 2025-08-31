# minecraft_ban
Récapitulatif des ban et des avertissement 
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Gestion des bans et avertissements</title>
<style>
  body {
    font-family: Arial, sans-serif;
    background: #1e1e1e;
    color: #f0f0f0;
    text-align: center;
    padding: 20px;
  }
  input, select, button {
    padding: 8px;
    margin: 5px;
    border-radius: 5px;
    border: none;
  }
  button {
    cursor: pointer;
    background: #4CAF50;
    color: white;
  }
  button:hover {
    background: #45a049;
  }
  table {
    width: 100%;
    margin-top: 20px;
    border-collapse: collapse;
  }
  th, td {
    padding: 10px;
    border: 1px solid #555;
  }
  th {
    background-color: #333;
  }
</style>
</head>
<body>

<h1>Gestion des bans et avertissements</h1>

<!-- Ajouter un joueur -->
<input type="text" id="playerName" placeholder="Nom du joueur">
<button onclick="addPlayer()">Ajouter le joueur</button>

<!-- Liste des joueurs -->
<table id="playerTable">
  <thead>
    <tr>
      <th>Pseudo</th>
      <th>Avertissements</th>
      <th>Bans</th>
      <th>Actions</th>
    </tr>
  </thead>
  <tbody>
    <!-- Les joueurs apparaîtront ici -->
  </tbody>
</table>

<script>
let players = [];

function addPlayer() {
  const name = document.getElementById('playerName').value.trim();
  if (!name) return alert("Entrez un pseudo !");
  
  if (players.find(p => p.name === name)) {
    return alert("Le joueur existe déjà !");
  }

  const newPlayer = { name: name, warnings: [], bans: [] };
  players.push(newPlayer);
  document.getElementById('playerName').value = '';
  renderTable();
}

function renderTable() {
  const tbody = document.getElementById('playerTable').querySelector('tbody');
  tbody.innerHTML = '';
  players.forEach((player, index) => {
    const tr = document.createElement('tr');
    tr.innerHTML = `
      <td>${player.name}</td>
      <td>${player.warnings.map(w => `${w.count} - ${w.reason}`).join('<br>')}</td>
      <td>${player.bans.map(b => `${b.duration} - ${b.reason}`).join('<br>')}</td>
      <td>
        <button onclick="addWarning(${index})">Ajouter avertissement</button>
        <button onclick="addBan(${index})">Ajouter ban</button>
      </td>
    `;
    tbody.appendChild(tr);
  });
}

function addWarning(index) {
  const count = parseInt(prompt("Combien d'avertissements voulez-vous ajouter ?"));
  if (isNaN(count) || count <= 0) return;
  const reason = prompt("Raison de l'avertissement :");
  if (!reason) return;
  players[index].warnings.push({ count, reason });
  renderTable();
}

function addBan(index) {
  const count = parseInt(prompt("Combien de bans voulez-vous ajouter ?"));
  if (isNaN(count) || count <= 0) return;
  const durationOptions = ["1 heure", "12 heures", "1 jour", "2 jours", "5 jours", "10 jours", "2 semaines", "1 mois", "Définitivement"];
  const duration = prompt(`Durée du ban :\n${durationOptions.join(", ")}`);
  if (!durationOptions.includes(duration)) return alert("Durée invalide !");
  const reason = prompt("Raison du ban :");
  if (!reason) return;
  for (let i = 0; i < count; i++) {
    players[index].bans.push({ duration, reason });
  }
  renderTable();
}
</script>

</body>
</html>
