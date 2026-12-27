# Missão Estelar V1

## Publicação
1. Extraia o ZIP. Crie um repositório no GitHub e envie os arquivos da pasta (package.json na raiz).
2. No Render, crie um Blueprint e conecte o repositório; o render.yaml configura o serviço. Alternativamente crie Web Service Node, build `npm install`, start `npm start`.
3. Abra a URL HTTPS do serviço. Crie uma sala e compartilhe a URL e o código com os alunos. Inicie com 5–40 jogadores. Abra Modo TV em outra aba e espelhe-a.
4. Para rodar localmente: Node 20+, `npm install`, `npm start`, http://localhost:3000.

Salas em memória: reiniciar o servidor apaga partidas. Reconexão na mesma aba recupera a sessão, mas a tarefa em andamento pode reiniciar a partir do progresso registrado. O servidor controla fases, perguntas e pontuação matemática; o progresso dos minigames é informado pelo cliente (não é antitrapaça). Minigames de organização usam seleção por clique, não arrastar. Não há áudio nesta versão. Não foi realizado teste de carga com 40 dispositivos. Use nomes fictícios ou apelidos; não há banco persistente.
