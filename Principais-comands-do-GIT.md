🧠 Principais Comandos do Git
Este tópico apresenta os comandos mais usados do Git com explicações simples e exemplos práticos. Ideal para consulta rápida e para quem está começando a usar controle de versão.

🔍 git status
Mostra o estado atual do repositório. Indica quais arquivos foram modificados, adicionados ou estão prontos para serem enviados com o commit.

Exemplo:
Digite git status para ver se há arquivos novos, modificados ou prontos para o commit.

➕ git add
Adiciona arquivos ao “staging area”, ou seja, prepara os arquivos para o commit.

Exemplos:

Para adicionar um arquivo específico: git add index.php

Para adicionar todos os arquivos modificados: git add .

✅ git commit
Salva as mudanças adicionadas no repositório com uma mensagem que descreve o que foi feito.

Exemplo:
git commit -m "Corrige bug de login e melhora layout do formulário"

📤 git push
Envia os commits feitos localmente para o repositório remoto (como o GitHub).

Exemplo:
git push origin main envia as alterações para a branch principal do repositório remoto.

📥 git pull
Baixa as alterações do repositório remoto e atualiza seu repositório local.

Exemplo:
git pull origin main traz as atualizações mais recentes da branch principal do repositório remoto.

🔄 git clone
Faz uma cópia completa de um repositório remoto na sua máquina local.

Exemplo:
git clone https://github.com/usuario/repositorio.git clona esse repositório para o seu computador.

🌿 git branch
Gerencia branches (ramificações). Você pode listar, criar ou deletar branches.

Exemplos:

git branch lista todas as branches locais.

git branch nova-feature cria uma nova branch chamada "nova-feature".

git branch -d nome apaga a branch "nome".

🚀 git checkout
Permite mudar para outra branch ou restaurar arquivos.

Exemplo:
git checkout develop muda para a branch chamada "develop".

A partir do Git 2.23, é possível usar também git switch develop para fazer a mesma coisa.

🔀 git merge
Usado para unir o conteúdo de uma branch com outra.

Exemplo:
Se você estiver na branch main e quiser unir as alterações da branch ajustes, use:
git merge ajustes

