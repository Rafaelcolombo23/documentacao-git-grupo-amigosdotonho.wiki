🔄 Criar e Resolver Pull Requests (PR)
O Pull Request (PR) é uma forma de propor mudanças em um repositório. Ele permite que outras pessoas revisem, discutam e aprovem antes de integrar o código à branch principal.

✅ Como Criar um Pull Request
Crie uma nova branch para trabalhar em uma funcionalidade ou correção.
Exemplo: git checkout -b nova-funcionalidade

Faça suas alterações no código e salve normalmente.

Adicione e faça commit das mudanças.
Exemplo:
git add .
git commit -m "Adiciona nova funcionalidade de cadastro"

Envie a branch para o repositório remoto.
Exemplo: git push origin nova-funcionalidade

Acesse o GitHub (ou outro serviço como GitLab/Bitbucket) e vá até o repositório.

O GitHub normalmente mostrará um botão para "Compare & Pull Request". Clique nele.

Escreva um título claro e uma descrição explicando o que foi feito.
Exemplo:

Título: Adiciona funcionalidade de cadastro de usuário

Descrição: Essa PR implementa a tela e validações do cadastro de usuário.

Clique em "Create Pull Request".

🔧 Como Resolver (Revisar e Mesclar) um Pull Request
Acesse o repositório e vá até a aba "Pull Requests".

Clique no PR que deseja revisar.

Leia a descrição, veja os arquivos modificados e, se necessário, comente com dúvidas ou sugestões.

Se tudo estiver certo, clique em "Merge pull request" para unir o código à branch principal (geralmente main ou master).

Depois de fazer o merge, o GitHub dá a opção de deletar a branch usada no PR, para manter o repositório organizado.

💡 Dicas Importantes
Sempre crie PRs em branches separadas da main.

Faça commits claros e com mensagens explicativas.

Use PRs como forma de revisar o código antes de integrá-lo.

Nunca faça commit direto na main sem revisão (em projetos colaborativos).

