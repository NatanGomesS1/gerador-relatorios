# Gerador de Relatórios (sem chat)

> **v2 em teste:** `v2.html` (https://natangomess1.github.io/gerador-relatorios/v2.html). O `index.html` continua sendo a versão em uso e só muda com autorização do Natan.
> O que a v2 muda: capa com Anúncios e Perfil lado a lado; manchete da capa por canal ("Os anúncios recuaram, mas o Perfil do Google avançou"); estimativa de retorno com anúncios + Perfil, em dois cenários (10% e a taxa do sistema), com aviso de contagem dupla; fator toque→ligação (`__ADS_FATOR_TOQUE__`, `__ADS_FATOR_VERSAO__`, `__ADS_FATOR_ORIGEM__`, `__ADS_TOQUES_LIGAR__`); página "Seu site no Google" (`__SITE_NO_AR_DESDE__`, `__SITE_ORG_WHATSAPP__`, `__SITE_ORG_TELEFONE__`, `__SITE_ADS_WHATSAPP__`, `__SITE_ADS_TELEFONE__`, `__SITE_EVOLUCAO_HTML__`); avaliações novas, nota e pendentes (`__GBP_AVALIACOES_NOVAS__`, `__GBP_NOTA_MEDIA__`, `__GBP_AVALIACOES_PENDENTES__`); mensagem do WhatsApp no modelo aprovado (curta ou completa); PDF montado no navegador, no tamanho de celular e com as barras, também no Android.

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
- **Pedidos de rota** ficam fora da contagem por padrão (o Google infla esse número). Nesse caso, contato do Perfil = ligações + WhatsApp + site, e as estimativas usam esse total. Marque a caixa só para clientes em que a visita à loja importa.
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
- Mês sem dado na evolução (ex.: Julho antes do acompanhamento): use `—`, e não `0`.

**Privacidade:** os dados ficam no navegador e não são enviados para lugar nenhum.

**Site (GA4/Search Console):** ainda não tem página. Quando o app gerar esses campos, a página é adicionada aqui.

**Regras de texto:** vêm do Agente de Relatórios (repositório `site-agropet`, pasta `agente-relatorios/` e skills em `.claude/skills/`). Ao mudar uma regra lá, atualize esta página também.

`grade.html` é uma página separada (Grade de Posições).

## Versão web do relatório (v2)

**O que é:** o mesmo relatório do PDF, com os mesmos campos, contas, textos e páginas que aparecem ou somem conforme os dados. Só o visual muda: uma coluna, letra grande, sem zoom. As páginas da web são as mesmas que o PDF monta (`render`), com CSS próprio (`WEB_CSS`), e não viram imagem.

**Endereço:** `https://natangomess1.github.io/gerador-relatorios/r/AAAA-MM/<código>/`.
- `AAAA-MM` é o mês do relatório, tirado de `__PERIODO__`.
- `<código>` é calculado a partir do nome do cliente e do mês (`idRelatorio`). O nome do cliente não aparece no endereço.
- Refazer o relatório do mesmo cliente e mês gera o mesmo endereço, então o link enviado continua valendo.

**Como publicar:**
1. Gere o relatório no `v2.html` e toque em **Baixar HTML** (arquivo `index.html`).
2. No GitHub, no repositório `gerador-relatorios`, use **Add file → Create new file**. Digite o caminho que aparece na tela (ex.: `r/2026-10/22bojsqsprd/index.html`), cole o conteúdo do arquivo e salve na `main`.
3. Em 1 ou 2 minutos, o link de **Copiar link** abre o relatório. Para atualizar, edite o mesmo arquivo.

> Atenção: este repositório é **público**. Tudo o que estiver em `r/` pode ser visto por qualquer pessoa no GitHub, mesmo com `noindex` na página.

**Prévia no WhatsApp (Open Graph):** título "NTN | Seu relatório mensal está disponível", descrição fixa e a imagem `og-relatorio.png` (1200 × 630), a mesma para todos os clientes, sem dado de cliente. O título da aba é "Relatório mensal · <mês>", sem o nome do cliente, porque o Analytics lê o título da página.

**Monitoramento (GTM + GA4):** o ID do container fica em `WEB.gtm` no `v2.html`, o mesmo para todos os clientes. Enquanto estiver vazio, o relatório sai sem GTM. Os eventos vão para o `dataLayer` e só levam o código do relatório e o mês:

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

**Consentimento:** o relatório não define consentimento. Valem as configurações do container (modo de consentimento, se estiver ativo).

**Validação:** abra o link publicado no **Tag Assistant** (tagassistant.google.com) e confira os 3 eventos. No GA4, vá em Administrador → **DebugView**, que recebe os eventos enquanto o Tag Assistant estiver conectado.

