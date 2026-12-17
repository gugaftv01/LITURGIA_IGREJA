# LITURGIA_IGREJA

Página de liturgia (programação de culto) da IASD Primavera.

Site: https://gugaftv01.github.io/LITURGIA_IGREJA/

## O que dá para fazer

- Tabela no formato da planilha: Horário | Liturgia / Atividade | Integrantes / Responsáveis | Sonoplastia.
- **Marcar o quadrado** quando cada momento começar: a hora marcada aparece em verde no lugar do horário, o previsto fica riscado embaixo e os próximos horários se ajustam ao atraso ou adiantamento.
- **Tocar no horário** para colocar um novo (o antigo fica riscado embaixo).
- **Tocar em qualquer quadrado** para editar o texto ali mesmo.
- **Segurar o título** de um momento: aparece "Você deseja selecionar este momento?" e, depois do Sim, as setas ⏫ Começo, ⬆️ Subir, ⬇️ Descer, ⏬ Fim e ✓ Pronto para levar o momento para onde quiser; os horários se refazem sozinhos.
- **+ Nova programação**: toque nos momentos **na ordem** em que vão acontecer; cada toque (no quadrado ou no +) entra no fim da fila, com o número da posição ao lado. Embaixo aparece a ordem completa, com × para tirar um item e "Limpar" para recomeçar. A programação abre na tabela pronta para preencher.
- **Enter / retorno do celular**: salva o quadradinho e já vai para o de baixo (no celular, o próximo campo; no computador, a mesma coluna da linha de baixo).
- **⠿ Arrastar** (no ✎ Editar): segure e leve para onde quiser. No título, o momento inteiro vai junto (título + as linhas dele) e os horários se refazem; numa linha comum, só ela muda de lugar, com o mouse ou com o dedo; uma faixa azul mostra onde ela vai ficar. Dá para desfazer.
- **+ Novo título**: acrescenta um título pronto (Recepção, Escola Sabatina, Louvor, Oração, Mensagem / pregador, Música especial, Provai e Vede, Cantinho das crianças, Ofertório, Momento da família, Sorteio, Peça, Dinâmica, Anúncios, Encerramento) ou um título com o nome que quiser, no fim ou depois de um momento escolhido. O Louvor já vem com duas linhas "↑ Música" presas a ele; a Escola Sabatina vem com "↑ Começo" e "↑ Final" presos a ela (1 hora); Recepção, Oração, Mensagem, Música especial, Oração, Mensagem, Música especial, Provai e Vede, Cantinho das crianças, Ofertório, Momento da família e Anúncios vêm com um quadradinho preso embaixo (tempo, quem vai fazer e o que o sonoplasta faz); a Recepção é uma linha só. Cada momento tem a sua cor.
- **🗑 Apagar programação** (ao lado de "+ Nova programação"): mostra todas as programações salvas, cada uma com uma lixeira; pede confirmação antes de apagar.
- **Arrastar uma linha para o lado** (no celular) para excluir, com a pergunta "Tem certeza que deseja excluir?". No título, dá para excluir o momento inteiro ou só o título.
- **+ Música** embaixo das músicas de cada louvor para acrescentar mais uma (os próximos horários passam 5 min para frente).
- **🗂 Apagar as que já passaram**: cada programação pode ter data; as que já passaram vêm marcadas para apagar de uma vez.
- **✎ Editar** para cores, acrescentar, mover ou apagar linhas.
- Imprimir (A4 deitada), Ajuda, Cor e fonte. Funciona no computador e no celular.

## Banco de dados

As programações ficam no Firebase Firestore, no projeto próprio `liturgia-igreja` (separado do DINAMICA_IGREJA), no documento `liturgia/programas`, com os campos `dados` (texto JSON com a lista de programações) e `atualizado` (número). Todos que abrem o link **veem** as mesmas programações, ao vivo. Só quem toca em **Entrar com Google** e está na lista de editores pode **mudar**; sem isso a página fica só para visualização. O login só é baixado quando alguém toca no botão (ou já entrou naquele aparelho), então a página continua leve para quem só vê.

Sem conexão, as mudanças do editor ficam salvas no aparelho e são enviadas quando a conexão volta. Antes de enviar, a página junta com o que está no banco: cada programação fica com a versão de quem mexeu nela.

### Regras do Firestore

As regras estão no arquivo [`firestore.rules`](firestore.rules). Quem garante que só editor grava são essas regras, não a página. Resumo:

- `liturgia/programas`: leitura para todos; criar/alterar só com conta Google (e-mail verificado) que tenha um documento em `editores/{e-mail}`; só os campos `dados` (texto, menos de 900 000 caracteres) e `atualizado` (número inteiro); apagar, nunca.
- `editores/{e-mail}`: cada pessoa só lê o próprio documento; ninguém grava pela página.
- Todo o resto: fechado.

### Como ligar (uma vez, no Firebase Console do projeto `liturgia-igreja`)

1. Authentication > Sign-in method: ative o provedor **Google**.
2. Authentication > Settings > Authorized domains: confirme que `gugaftv01.github.io` está na lista.
3. Firestore Database > Dados: crie a coleção `editores` e, dentro dela, um documento para cada editor com o **ID igual ao e-mail Gmail dele, em minúsculas** (pode ter um campo qualquer, por exemplo `nome`).
4. Firestore Database > Regras: cole o conteúdo de `firestore.rules` e publique.

Para acrescentar ou tirar um editor, crie ou apague o documento dele em `editores` no console. Nenhum e-mail fica no código do site.
