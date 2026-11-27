# Gerador de Relatórios (sem chat)

> **v2 em teste:** `v2.html` (https://natangomess1.github.io/gerador-relatorios/v2.html). O `index.html` continua sendo a versão em uso e só muda com autorização do Natan.
> O que a v2 muda: capa com Anúncios e Perfil lado a lado; estimativa de retorno só com os anúncios (sem somar com o Perfil); fator toque→ligação (`__ADS_FATOR_TOQUE__`, `__ADS_FATOR_VERSAO__`, `__ADS_FATOR_ORIGEM__`, `__ADS_TOQUES_LIGAR__`); página "Seu site no Google" (`__SITE_NO_AR_DESDE__`, `__SITE_ORG_WHATSAPP__`, `__SITE_ORG_TELEFONE__`, `__SITE_ADS_WHATSAPP__`, `__SITE_ADS_TELEFONE__`, `__SITE_EVOLUCAO_HTML__`); avaliações novas, nota e pendentes (`__GBP_AVALIACOES_NOVAS__`, `__GBP_NOTA_MEDIA__`, `__GBP_AVALIACOES_PENDENTES__`); mensagem do WhatsApp no modelo aprovado (curta ou completa); PDF montado no navegador, no tamanho de celular e com as barras, também no Android.

Página única que transforma a tabela de placeholders do app em relatório PDF no formato de celular.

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
