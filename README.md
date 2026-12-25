# Gerador de Relatórios (sem chat)

> **v2 em teste:** `v2.html` (https://natangomess1.github.io/gerador-relatorios/v2.html). O `index.html` continua sendo a versão em uso e só muda com autorização do Natan.
> O que a v2 muda: capa com Anúncios e Perfil lado a lado; manchete da capa por canal ("Os anúncios recuaram, mas o Perfil do Google avançou"); frase "N serviços já pagam o mês" na capa; duas estimativas de retorno, fraca (1 em cada 10 contatos) e média (3 em cada 10), por canal, lado a lado e nunca somadas (cliente só de Perfil também tem), as mesmas na mensagem completa do WhatsApp; se a taxa da planilha for menor, vale a da planilha; páginas cheias apertam só os espaços até caber, sem diminuir a letra, e o painel avisa se ainda passarem do rodapé; aviso no painel quando `__GBP_EVOLUCAO_HTML__` e `__COMPARATIVO_TABELA__` trazem totais diferentes para o mesmo mês (o gráfico usa o do comparativo, o mesmo da capa); fator toque→ligação (`__ADS_FATOR_TOQUE__`, `__ADS_FATOR_VERSAO__`, `__ADS_FATOR_ORIGEM__`, `__ADS_TOQUES_LIGAR__`); página "Seu site no Google" (`__SITE_NO_AR_DESDE__`, `__SITE_ORG_WHATSAPP__`, `__SITE_ORG_TELEFONE__`, `__SITE_ADS_WHATSAPP__`, `__SITE_ADS_TELEFONE__`, `__SITE_EVOLUCAO_HTML__`); avaliações novas, nota e pendentes (`__GBP_AVALIACOES_NOVAS__`, `__GBP_NOTA_MEDIA__`, `__GBP_AVALIACOES_PENDENTES__`); mensagem do WhatsApp no modelo aprovado (curta ou completa); página "O que fizemos" obrigatória (sem ela, PDF, impressão e arquivo web não saem); cliente com `__SITE_HONORARIO__` e sem dados do site ganha a página "Seu site ficou sem medição"; visualizações: o total (`__GBP_IMPRESSOES__`) aparece só no painel, não no relatório, e a página do Perfil mostra as da Pesquisa quando vierem `__GBP_IMPRESSOES_PESQUISA__` e `__GBP_IMPRESSOES_PESQUISA_ANTERIOR__` (opcionais; `__GBP_IMPRESSOES_MAPS__` e `__GBP_IMPRESSOES_MAPS_ANTERIOR__` vão para a tabela); PDF montado no navegador, no tamanho de celular e com as barras, também no Android.

Página única que transforma a tabela de placeholders do app em relatório PDF no formato de celular.

> **Versão web (só na v2):** a seção **Versão web** do `v2.html` baixa o mesmo relatório como página HTML para o celular. Detalhes em [Versão web do relatório](#versão-web-do-relatório-v2).


**Como usar**
1. Abra a página: `https://natangomess1.github.io/gerador-relatorios/`.
2. Cole a tabela que o app gera (`__CLIENTE__ ...`) ou um JSON com os mesmos campos.
3. Toque em **Gerar relatório**.
4. Em "O que fizemos no mês", copie o histórico de atividades do seu sistema e cole no campo do canal certo (Perfil no Google, Anúncios, Site), uma ação por linha. Canal vazio não aparece.
5. Se quiser, escolha a **logo do cliente** (PNG com fundo transparente). Ela aparece pequena no topo da capa e fica guardada só no seu navegador, ligada ao nome do cliente.
6. Se souber, preencha o total de **avaliações** do Perfil. Revise os "Próximos passos".
7. Em **Mensagem para o WhatsApp**, confira o resumo de 3 linhas, coloque o nome de quem recebe e toque em **Copiar mensagem**. Se editar o texto, ele não é refeito sozinho; **Refazer texto** volta ao automático.
8. Toque em **Baixar PDF** e escolha "Salvar como PDF".

**No celular:** o menu do topo leva direto a cada parte (Dados, Mensagem, O que fizemos, Ajustes, Passos, Prévia), e a barra de baixo deixa Atualizar, Copiar mensagem e Baixar PDF sempre à mão.

**O que ela faz sozinha**
- Detecta os canais: só Ads, só GBP ou os dois. Páginas de canal ausente somem.
- Faz as contas: comparação com o mês anterior, custo por contato, contatos por dia, WhatsApp x ligação e cenários de retorno (a partir da hipótese de % e ticket).
- Escreve as frases por regra (manchete, tendência, maioria) e sugere 3 próximos passos.
- **Pedidos de rota** ficam fora da contagem por padrão (o Google infla esse número). Nesse caso, contato do Perfil = ligações + WhatsApp + site, e as estimativas usam esse total. Marque a caixa só para clientes em que a visita à loja importa. Desmarcada, as rotas continuam no relatório (bloco à parte na página do Perfil e linha "fora da contagem" na tabela final), mas não contam como contato nem na estimativa. A caixa vem marcada sozinha quando o total da tabela já inclui as rotas (cliente com IncluirRotas na planilha), e a sua escolha fica guardada por cliente neste navegador.
- **Botão "Site" do Perfil que abre o WhatsApp** (cliente sem site, LinkPerfilWhatsApp na planilha): marque a caixa em Ajustes. Os cliques no site passam a contar como WhatsApp e o relatório não fala em site. Também fica guardada por cliente.
- **"O que fizemos no mês"** muda de cliente para cliente: ao gerar outro cliente, os três campos são limpos.
- Avisa quando o Perfil tem menos de 10 avaliações: o relatório ganha uma página sobre isso e o passo "pedir avaliação aos clientes". O total pode vir do campo da tela ou de `__GBP_AVALIACOES__` na tabela.
- Escreve a mensagem do WhatsApp com a mesma manchete da capa, o número com comparação e o passo mais importante (avaliações primeiro, se o perfil tiver poucas). Não leva estimativa em R$, porque fora do PDF ela pode ser lida como promessa.
- Confere os dados e avisa só no painel, sem ir para o PDF: soma das campanhas diferente do total, partes que não fecham, falta de mês anterior ou de hipótese.

**Campos opcionais da tabela** (aceita `__CAMPO__<tab>valor` ou `__CAMPO__ = valor`)
- `__CONTATO_NOME__`: primeiro nome de quem recebe no cliente (ex.: Luiz), usado na saudação do WhatsApp. `__RESPONSAVEL__` é quem prepara (você) e vai no rodapé da capa. Sem `__CONTATO_NOME__`, o gerador usa `__PRIMEIRO_NOME__` só se ele for diferente do responsável.
- `__ADS_WHATSAPP_SITE__`: WhatsApp de quem clicou no anúncio e passou pela página do site. Soma no WhatsApp do anúncio, com a nota "(N pela página do site)". Na tabela final aparece separado. No comparativo, use a linha "WhatsApp pelo site (anúncio)".
- `__ADS_VISITAS_LOJA__`: visitas à loja estimadas pelo Google (loja física). Bloco separado na página de anúncios. **Não** entra nos contatos nem nas estimativas. No comparativo, use a linha "Visitas à loja (anúncio)".
- `__AVISO_MUDANCA__`: uma frase sobre algo que mudou no mês (ex.: o anúncio passou a levar para a página). Aparece em destaque na página de anúncios.
- `__NOTA_NUMEROS__`: texto curto em HTML (título `<h3>` e parágrafos `<p>`) que vira a página "Antes dos números", logo depois da capa. Outras marcações são removidas.
- `__GBP_AVALIACOES__`: total de avaliações do Perfil.
- `__GBP_AVALIACOES_ANTERIOR__`: total de avaliações no fim do mês anterior (ou a linha "Avaliações (total)" no comparativo). Sai na tabela final.
- `__GBP_IMPRESSOES_ANTERIOR__`: vezes que o Perfil apareceu no mês anterior. Também vale a linha "Vezes que o Perfil apareceu" no comparativo. Sai como "Em outubro, apareceu N vezes." na página do Perfil.
- `__ATIVIDADES_MES__`: o que foi feito no Perfil no mês (texto ou lista em HTML, uma ação por linha). Preenche o campo "Perfil no Google" de "O que fizemos" quando ele está vazio; revise antes de baixar.
- Mês sem dado na evolução (ex.: Julho antes do acompanhamento): use `—`, e não `0`.

**Privacidade:** os dados ficam no navegador e não são enviados para lugar nenhum.

**Site (GA4/Search Console):** ainda não tem página. Quando o app gerar esses campos, a página é adicionada aqui.

**Site na v2:** a página usa os campos `__SITE_*__`. `__SITE_ORG_WHATSAPP__` e `__SITE_ORG_TELEFONE__` contam cliques; `__SITE_EVOLUCAO_HTML__` conta por sessão. Quando a evolução do mês é menor que a soma dos cliques, ela é o número de contatos e os cliques aparecem como detalhe. Se for maior, valem os dois campos e o painel avisa. Cliente só de anúncios e site tem os dois na capa. Eles só somam num total quando `__ADS_WHATSAPP_SITE__` cobre os contatos do site vindos do anúncio (assim ninguém entra duas vezes); senão, ficam lado a lado sem total. Anúncios e Perfil nunca somam. Sem Perfil contratado (`__GBP_HONORARIO__` zerado), `__ADS_TELEFONE_PERFIL__` aparece como "Toque para ligar". `__ADS_LIGACOES_PERDIDAS__` vira o bloco "ligações sem atender" e um passo do mês; `__ADS_LIGACOES_TOTAL__` aparece só no painel. Se o mês anterior do site vier zerado, o gráfico mês a mês fica fora e o painel avisa (pode ser falta de medição). Com menos de 10 contatos nos anúncios, o texto fala em contatos, não em pessoas, e não calcula média por dia.

**Regras de texto:** vêm do Agente de Relatórios (repositório `site-agropet`, pasta `agente-relatorios/` e skills em `.claude/skills/`). Ao mudar uma regra lá, atualize esta página também.

`grade.html` é uma página separada (Grade de Posições).

## Versão web do relatório (v2)

**O que é:** o mesmo relatório do PDF, com os mesmos campos, contas, textos e páginas que aparecem ou somem conforme os dados. Só o visual muda: uma coluna, letra grande, sem zoom. As páginas da web são as mesmas que o PDF monta (`render`), com CSS próprio (`WEB_CSS`), e não viram imagem.

**Como enviar (padrão, privado):** gere o relatório e toque em **Enviar arquivo**. No celular abre a tela de compartilhar: escolha o WhatsApp e o cliente. No computador o arquivo é baixado (`Relatorio-NTN-Outubro-2026.html`) para anexar no WhatsApp como documento. O relatório não fica publicado em lugar nenhum: só quem recebeu o arquivo vê.
- O nome do cliente não vai no nome do arquivo nem no título da página, porque o Analytics registra os dois.
- Monitoramento com arquivo aberto no aparelho: o arquivo chama o Tag Manager normalmente (testado: o `gtm.js` é pedido e os eventos entram no `dataLayer`). No GA4, a página aparece com o endereço do arquivo no aparelho (`file:///…/Relatorio-NTN-…html`), e o relatório é identificado pelo `relatorio_id`. Ainda não confirmado com um container real: no iPhone, a pré-visualização do WhatsApp pode abrir o arquivo sem rodar scripts (aí o relatório aparece, mas não conta visita). Conferir no GA4 → Tempo real ao abrir o primeiro arquivo enviado.

**Publicar como link (opcional, fica público):** só se o cliente não conseguir abrir o arquivo. Fica em `https://natangomess1.github.io/gerador-relatorios/r/AAAA-MM/<código>/`.
- `AAAA-MM` é o mês do relatório, tirado de `__PERIODO__`; `<código>` é calculado a partir do nome do cliente e do mês (`idRelatorio`). Refazer o relatório do mesmo cliente e mês gera o mesmo endereço.
- Como publicar: abra "Publicar como link", toque em **Copiar HTML**, abra o link **criar o arquivo no GitHub** (ou **trocar o que já existe**), cole e toque em **Commit changes**. Em 1 ou 2 minutos o link abre.

> Atenção: este repositório é **público**. Tudo o que estiver em `r/` pode ser visto por qualquer pessoa no GitHub, mesmo com `noindex` na página, inclusive investimento e honorários.

**Prévia no WhatsApp (Open Graph):** título "NTN | Seu relatório mensal está disponível", descrição fixa e a imagem `og-relatorio.png` (1200 × 630), a mesma para todos os clientes, sem dado de cliente. O título da aba é "Relatório mensal · <mês>", sem o nome do cliente, porque o Analytics lê o título da página.

**Prévia:** o botão **Ver como o cliente vê** abre a versão web na tela do gerador, antes de enviar. A prévia sai sem GTM e sem eventos, para não contar como leitura do cliente.

**Monitoramento (GTM + GA4 + Clarity):** o ID do container vai no campo **ID do Google Tag Manager** da seção Versão web. É o mesmo para todos os clientes e fica guardado no aparelho (celular e computador guardam cada um o seu; cole uma vez em cada). Enquanto estiver vazio, o relatório sai sem GTM. O GA4 e o Clarity são ligados **dentro do GTM**, uma vez só, e passam a valer para todos os relatórios publicados com aquele ID. Os eventos vão para o `dataLayer` e só levam o código do relatório e o mês:

| Evento | Quando | Parâmetros |
|---|---|---|
| `relatorio_visualizado` | ao abrir (uma vez) | `relatorio_id`, `competencia` |
| `relatorio_rolagem` | ao chegar em 25, 50, 75 e 90% da página (uma vez cada) | `relatorio_id`, `competencia`, `percentual_rolagem` |
| `relatorio_tempo` | com 10, 30, 60, 120 e 300 s de página visível (uma vez cada) | `relatorio_id`, `competencia`, `segundos_engajados` |

O tempo de engajamento do próprio GA4 (`user_engagement`) também é medido pela tag do Google.

Para configurar no GTM (uma vez):
1. Variáveis → Nova → **Variável da camada de dados** para cada nome: `relatorio_id`, `competencia`, `percentual_rolagem`, `segundos_engajados`.
2. Acionador → **Evento personalizado**, nome `^relatorio_(visualizado|rolagem|tempo)$`, marcar "Usar correspondência de expressão regular".
3. Tag → **Google Analytics: evento do GA4**, com o ID da propriedade, nome do evento `{{Event}}`, os 4 parâmetros acima ligados às variáveis e o acionador do passo 2.
4. A tag do Google (página) continua como está. Se a "Medição otimizada" do GA4 tiver **Rolagens** ligada, desligue para não contar os 90% duas vezes.
5. No GA4: Administrador → Definições personalizadas → criar dimensões de evento `relatorio_id` e `competencia`, e métricas ou dimensões para `percentual_rolagem` e `segundos_engajados`.

Para ligar o **Clarity** (uma vez):
1. Em clarity.microsoft.com, crie um projeto (ex.: "Relatórios NTN") e copie o **ID do projeto**.
2. No Clarity, em Configurações → **Mascaramento**, escolha **Estrito**. Assim as gravações não guardam o texto da página (nome do cliente e números), só o movimento.
3. No GTM: Tag → Nova → **Galeria de modelos da comunidade** → "Microsoft Clarity - Official" → cole o ID do projeto → acionador **All Pages** (Todas as páginas). Publique o container.
4. Para separar por relatório no Clarity, crie uma tag **HTML personalizado** com `<script>window.clarity&&clarity('set','relatorio_id',{{relatorio_id}});</script>`, acionada pelo evento `relatorio_visualizado`.

**Consentimento:** o relatório não define consentimento. Valem as configurações do container (modo de consentimento, se estiver ativo).

**Validação:** abra o link publicado no **Tag Assistant** (tagassistant.google.com) e confira os 3 eventos. No GA4, vá em Administrador → **DebugView**, que recebe os eventos enquanto o Tag Assistant estiver conectado.

