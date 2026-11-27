# Academia de Redes & Cloud

Site estático e offline de estudos em português, com 80 etapas (72 aulas e 8 provas), XP, elos, quizzes, laboratórios, anotações e backups.

## Publicar gratuitamente no GitHub Pages

1. Crie um repositório no GitHub (ex.: `academia-redes-cloud`).
2. Faça upload do arquivo `index.html` na **raiz** do repositório (o arquivo `lessons.json` é opcional; o conteúdo já está embutido no HTML).
3. Abra **Settings → Pages → Build and deployment**.
4. Em **Source**, escolha **Deploy from a branch**. Selecione **main** e pasta **/(root)**. Salve.
5. Aguarde a publicação. A URL geralmente será `https://SEU-USUARIO.github.io/academia-redes-cloud/`.

O site funciona sem backend e sem API. O progresso é salvo no `localStorage` do navegador e **não sincroniza entre aparelhos**. Use os botões **Backup** e **Restaurar** para transferir o progresso. Não limpe dados do site sem backup.

## Uso e limites

- 72 aulas com conteúdo autoral, exemplos, uma questão de revisão e um laboratório orientado em cada uma.
- 8 provas de 10 questões, aprovação a partir de 80%.
- XP por quiz, laboratório e aprovação; não há XP duplicado.
- Os laboratórios são autodeclarados: o site verifica texto mínimo, **não valida tecnicamente** a resposta escrita.
- As questões das provas revisitam perguntas das aulas e não simulam a complexidade integral dos exames oficiais.
- O conteúdo serve como roteiro introdutório e intermediário; estude também os objetivos oficiais atuais da CCNA e AZ-900.
- Não crie recursos Azure pagos sem confirmar custos e controles de orçamento.

## Atualizações

Substitua `index.html` por uma versão nova. O progresso continuará no mesmo navegador/domínio enquanto a chave de armazenamento e o formato permanecerem compatíveis. Faça backup antes de atualizar.
