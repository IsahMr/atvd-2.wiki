Atividade 2 - Como Fazer um "Olá Mundo" em php

Tutorial 2

Primeiro, para baixar o XAMPP, precisamos entrar no site https://www.apachefriends.org/pt_br/index.html e clique em "Baixar" no canto superior esquerdo.

Para executar o Apache e o MySQL, abra o XAMPP e o configure, logo em seguida clique em "Start" que fica o Apache e o MySQL

Depois, crie um arquivo chamado de "index.php" no VSCode e para criar arquivos no "index.php", crie um arquivo novo na área de trabalho e abra essa pasta no VSCode

Assim que você colocar a pasta no Workspace do VSCode, na primeira linha coloque "html:5", que ela fará uma base de código em linguagem html

Agora, para fazer uma tag em php, digite <?php

E, para se fazer um comando ECHO, escreva Echo"Ola Mundo" em baixo da tag php, agora em baixo da sua frase, coloque ?>

Tutorial 2

1.Agora, para criar uma conexão entre o banco de dados mysql e uma página php, crie as variáveis com $, assim: $servidor = "localhost"; $usuario = "escola"; $senha = "123"; $nomedb = "escola";

e para testar se essa conexão dará certo, faça isso: $conn = new mysqli ($servidor, $usuario, $senha, $nomedb);

if ($conn->connect_error){

 die("Conexao Falhou:" . $conn->connect_error);
}

echo "Conectado ao Banco de Dados" . "
";

3.E pra finalizar, coloque a tag ?> para fechar a tag do php

Tutorial 3

1.Primeiro, inicie a conexão como no tutorial 2 2.Vá até o VsCode e abaixo da conexão, coloque esses códigos:

$sql = "SELECT * FROM agenda"; $result = $conn->query($sql);

if ($result->num_rows > 0) { // output data of each row while($row = $result->fetch_assoc()) { echo "id: " . $row["id"]. " - Name: " . $row["nome"]. " " . $row["sobrenome"]. "
"; } } else { echo "0 results"; } $conn->close(); ?> 3.E Assim, teste no "localhost"
