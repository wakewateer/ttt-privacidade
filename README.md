# Política de privacidade - TTT (Trade To Text)

Última atualização: 30/12/2026. Vale para a versão 1.12.2 da extensão.

[English version below](#privacy-policy---ttt-trade-to-text)

A TTT é uma extensão para o Chrome que copia, como texto, os itens que o parceiro colocou em uma troca da Steam e, se você quiser, inclui o preço estimado de cada um.

## Resumo

- A TTT não tem servidor próprio, conta, anúncios nem ferramentas de estatística, e o desenvolvedor não recebe nenhum dado seu.
- Com "Valor estimado da troca" ligado, os nomes dos itens de CS2 do parceiro são enviados à API da OpenSkin para consultar os preços. Essa opção vem desligada.
- As configurações ficam salvas só no seu navegador.

## O que a extensão lê

A TTT só funciona em páginas que começam com `https://steamcommunity.com/tradeoffer/new/`. Nelas, ela lê os dados dos itens que o parceiro colocou na troca: nome, jogo, desgaste, tipo (como StatTrak ou Souvenir), número do acabamento e identificadores do item na Steam.

Se a Steam não tiver carregado os dados de algum item, a TTT repete à própria Steam a consulta que a página faz ao inventário do parceiro. Para isso, usa o identificador da sua sessão e o SteamID do parceiro, que já estão na página. Esses dois dados são enviados somente à Steam, e a TTT não os guarda.

A TTT não lê sua senha, seus dados de pagamento nem suas mensagens.

## O que é enviado para fora do navegador

**OpenSkin (`api.openskin.dev`).** Com "Valor estimado da troca" ligado, a TTT envia o nome de cada item de CS2 do parceiro e, em facas e armas Doppler, a fase. A consulta é feita quando o item entra na troca, quando você copia ou quando você reavalia. A TTT não envia seu SteamID, o do parceiro, o link da troca nem os cookies da Steam. Como em qualquer conexão com a internet, a OpenSkin pode ver seu endereço IP e informações básicas do navegador. O uso que ela faz desses dados depende das regras dela.

**Links de histórico de preço.** O painel "Avaliação avançada" mostra links para Pricempire, SteamAnalyst e cs2.sh. Nada é enviado a esses sites até você clicar em um link. Ao clicar, o site abre em outra aba com o nome do item no endereço.

Todas essas conexões usam HTTPS.

## O que fica salvo no navegador

No armazenamento local do site `steamcommunity.com`, no seu navegador, ficam:

- as opções escolhidas no menu da extensão;
- a posição e o tamanho do painel "Avaliação avançada", e se ele está minimizado;
- a hora em que a OpenSkin recusou uma consulta em lote, para a extensão não insistir nela por 24 horas.

Os preços consultados ficam só na memória da página e somem quando ela é fechada ou recarregada. Mensagens de diagnóstico, com nomes e preços dos itens, aparecem no console do navegador e não são enviadas a ninguém.

Para apagar o que ficou salvo, limpe os dados do site `steamcommunity.com` nas configurações do Chrome. Isso também encerra sua sessão na Steam. Remover a extensão não apaga esses dados automaticamente.

## Área de transferência

A TTT grava a lista de itens na área de transferência quando você clica em copiar ou reavaliar. Com "Copiar rápido" ligado, ela grava também sempre que os itens do parceiro mudam. Ela não lê o que já estava na área de transferência.

## Permissões

- `clipboardWrite`: gravar a lista na área de transferência.
- `https://steamcommunity.com/tradeoffer/new/*`: ler os itens na página da troca. A extensão não tem acesso às outras páginas da Steam.
- `https://api.openskin.dev/*`: consultar os preços.

## Uso limitado dos dados

O uso das informações recebidas pela TTT segue a [Política de Dados do Usuário da Chrome Web Store](https://developer.chrome.com/docs/webstore/program-policies/limited-use), incluindo os requisitos de Uso Limitado. Os dados são usados apenas para copiar os itens e mostrar os preços. Não são vendidos, não são usados para publicidade nem para análise de crédito, e não são lidos pelo desenvolvedor.

## Mudanças e contato

Se a extensão passar a tratar dados de outra forma, esta página será atualizada, com uma nova data no topo. Para dúvidas, use o contato do desenvolvedor na página da TTT na Chrome Web Store.

A TTT não é afiliada à Valve, à Steam, à OpenSkin nem aos sites citados.

---

# Privacy policy - TTT (Trade To Text)

Last updated: December 30, 2026. Applies to version 1.12.2.

TTT is a Chrome extension that copies the items your trade partner added to a Steam trade as text, optionally with an estimated price for each one.

**Summary.** TTT has no server, accounts, ads or analytics, and the developer receives none of your data.

**What it reads.** TTT only runs on pages starting with `https://steamcommunity.com/tradeoffer/new/`. It reads the partner's items in the trade: name, game, wear, type, finish number and Steam item identifiers. If Steam has not loaded an item, TTT repeats the page's own partner inventory request to Steam, using your session identifier and the partner's SteamID, both already on the page. These two values are sent only to Steam and are not stored by TTT. TTT does not read your password, payment details or messages.

**What it sends.** If you turn on "Valor estimado da troca" (estimated trade value, off by default), TTT sends the names of the partner's CS2 items, and the phase of Doppler items, to the OpenSkin API (`api.openskin.dev`) to look up prices. This happens when an item is added to the trade, when you copy and when you re-evaluate. It does not send SteamIDs, the trade link or Steam cookies. As with any internet connection, OpenSkin can see your IP address and basic browser information, and its own rules apply to that data. Links to Pricempire, SteamAnalyst and cs2.sh contact those sites only when you click them, with the item name in the address. All connections use HTTPS.

**What it stores.** Your menu options, the panel's position, size and minimized state, and the time OpenSkin last refused a batch request are kept in your browser's local storage for `steamcommunity.com`. Prices are kept only in the page's memory. Diagnostic messages with item names and prices appear in the browser console and are sent to nobody. To delete the stored data, clear the site data for `steamcommunity.com` in Chrome, which also signs you out of Steam. Removing the extension does not delete it automatically.

**Clipboard.** TTT writes the item list to the clipboard when you copy or re-evaluate, and whenever the partner's items change if "Copiar rápido" (quick copy) is on. It does not read the clipboard.

**Permissions.** `clipboardWrite` writes the list to the clipboard, `https://steamcommunity.com/tradeoffer/new/*` reads the items on the trade page (TTT has no access to other Steam pages), and `https://api.openskin.dev/*` looks up prices.

**Limited Use.** TTT's use of information it receives adheres to the [Chrome Web Store User Data Policy](https://developer.chrome.com/docs/webstore/program-policies/limited-use), including the Limited Use requirements. Data is used only to copy the items and show prices. It is not sold, used for advertising or creditworthiness, or read by the developer.

**Changes and contact.** If the way TTT handles data changes, this page will be updated with a new date. For questions, use the developer contact on the TTT page in the Chrome Web Store.

TTT is not affiliated with Valve, Steam, OpenSkin or the other sites mentioned.
