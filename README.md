ï»¿# negocio-no-chatgpt ê¢â¬â ficha do negêÂ³cio para a IA

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


[![Seu negêÂ³cio no ChatGPT](guia/assets/banner.jpg)](https://inematds.github.io/negocio-no-chatgpt/guia/)

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

ê°Å¸Å½Â¬ VêÂ­deo: https://www.youtube.com/watch?v=YUlRfOmXK1c êÂ· Short: https://youtube.com/shorts/oSKT2cQBAQw

Quando alguêÂ©m perguntar ao ChatGPT onde comprar o que vocêÂª vende, o seu negêÂ³cio pode aparecer. A ficha do negêÂ³cio para a IA deixa tudo pronto em 10 minutos.

## O que êÂ©

Desde 10/11/2026 o ChatGPT tem, em teste, um cadastro oficial para negêÂ³cios. Mas no Brasil a loja fêÂ­sica e o restaurante ainda nêÂ£o conseguem se cadastrar, e mesmo quem consegue sêÂ³ aparece se a IA entender o negêÂ³cio. O **negocio-no-chatgpt** êÂ© um kit grêÂ¡tis para o dono de negêÂ³cio que quer ser encontrado pela IA: ele monta a **ficha do negêÂ³cio para a IA** (o texto pronto e o bloco de dados que vai no site) e dêÂ¡ uma nota ao seu site com a lista do que corrigir. TambêÂ©m traz o passo a passo do cadastro, sêÂ³ com o que a OpenAI confirmou. Precisa sêÂ³ de um computador com Python, que êÂ© grêÂ¡tis.

## ê°Å¸ââ Guia de uso

Guia completo (landing + passo a passo): **https://inematds.github.io/negocio-no-chatgpt/guia/**

## O recurso e o Brasil

**Businesses in ChatGPT** estêÂ¡ em beta desde 10/11/2026. No **Business Hub**, negêÂ³cios elegêÂ­veis podem reivindicar e verificar a ficha, atualizar informaêÂ§êÂµes e conectar um feed de produtos. Os fatos usados aqui vêÂªm exclusivamente de [FONTES.md](FONTES.md).

**Brasil:** lojas fêÂ­sicas e restaurantes ainda sêÂ³ podem reivindicar fichas existentes nos EUA. NegêÂ³cios online podem tentar; depende das checagens da OpenAI. O Business Agent ainda êÂ© sêÂ³ para e-commerce e serviêÂ§os online elegêÂ­veis nos EUA. NêÂ£o hêÂ¡ lista de paêÂ­ses publicada. Cadastro nêÂ£o garante vendas ou posiêÂ§êÂ£o.

Kit pêÂºblico INEMA, pequeno, em Python 3, sêÂ³ com biblioteca padrêÂ£o: sem pip, sem conta de API.

## InstalaêÂ§êÂ£o

Tenha Python 3 instalado (Git êÂ© opcional: dêÂ¡ para [baixar o ZIP](https://github.com/inematds/negocio-no-chatgpt/archive/refs/heads/main.zip)). NêÂ£o hêÂ¡ dependêÂªncias para instalar. **No Windows, troque `python3` por `py`** em todos os comandos.

```bash
git clone https://github.com/inematds/negocio-no-chatgpt
cd negocio-no-chatgpt
```

## Prepare a ficha

```bash
python3 ficha.py
```

Responda uma pergunta por vez. No tipo, vale o nêÂºmero ou o nome (1 loja fêÂ­sica, 2 restaurante, 3 serviêÂ§o local, 4 loja virtual, 5 serviêÂ§o online) e sinêÂ´nimos comuns como ê¢â¬Åpadariaê¢â¬Â; resposta que nêÂ£o serve (tipo, telefone, e-mail, site) êÂ© perguntada de novo, sem perder o resto. O mêÂ©todo **ficha do negêÂ³cio para a IA** produz `ficha.md`, `jsonld.html`, `jsonld.json` e `checklist.md` em `minha-ficha/`. Revise antes de publicar. O script nunca usa rede.

Para usar um arquivo com as mesmas chaves das perguntas, copie e edite [respostas.json](exemplos/padaria/respostas.json). Produtos/serviêÂ§os sêÂ£o uma lista; perguntas frequentes sêÂ£o atêÂ© cinco objetos com `pergunta` e `resposta`. Os nomes exatos das chaves estêÂ£o no exemplo. Somente `nome`, `o_que_vende`, `tipo` e pelo menos um entre `cidade` e `site` sêÂ£o obrigatêÂ³rios. Telefone, WhatsApp, e-mail e site sêÂ£o validados quando preenchidos.

```bash
python3 ficha.py --de exemplos/padaria/respostas.json --saida exemplos/padaria/minha-ficha
```

SaêÂ­da real:

```text
ficha do negêÂ³cio para a IA gerada em exemplos/padaria/minha-ficha/
Arquivos: ficha.md, jsonld.html, jsonld.json, checklist.md
```

Cole os textos de `ficha.md` no site, nos perfis e nos campos correspondentes do Business Hub, se elegêÂ­vel. Cole `jsonld.html` no `<head>` do site; `jsonld.json` contêÂ©m os mesmos dados em JSON puro. Siga `checklist.md` e o [passo a passo do cadastro](CADASTRO.md).

HorêÂ¡rios reconhecidos: `seg-sex 9h-18h, sêÂ¡b 9h-13h`, `ter 9h30-18h`, `dom 09:00-12:00`. Separe perêÂ­odos por vêÂ­rgula ou ponto e vêÂ­rgula. Se algum trecho nêÂ£o for reconhecido, o campo `openingHours` inteiro êÂ© omitido e o checklist avisa; o texto original continua na ficha. NêÂ£o hêÂ¡ adivinhaêÂ§êÂ£o de horêÂ¡rio.

## Confira o site

```bash
python3 checar_site.py exemplos/sites/bom/index.html
python3 checar_site.py https://seu-site.com.br
python3 checar_site.py seu-site.html --robots caminho/robots.txt --llms caminho/llms.txt
python3 checar_site.py exemplos/sites/bom/index.html --json
```

Trecho da saêÂ­da real do exemplo bom:

```text
ficha do negêÂ³cio para a IA ê¢â¬â nota: 100/100

OK
- OAI-SearchBot liberado nesta pêÂ¡gina; sem meta noindex.
- JSON-LD vêÂ¡lido com tipo de negêÂ³cio.
- TêÂ­tulo e descriêÂ§êÂ£o dentro dos tamanhos recomendados pelo kit.
- Contato e localizaêÂ§êÂ£o legêÂ­veis no texto da pêÂ¡gina.
- Texto visêÂ­vel: 198 palavras (mêÂ­nimo do kit: 150).
- llms.txt presente: opcional, sem garantia de efeito.

CORRIGIR
- Nenhum item.
```

O checador usa HTMLParser e lêÂª HTML, sem executar JavaScript. Para arquivo local, procura `robots.txt` e `llms.txt` na mesma pasta, ou usa os caminhos indicados. Para URL, faz somente GET com urllib, timeout de 15 segundos por requisiêÂ§êÂ£o, atêÂ© cinco redirecionamentos por recurso e leitura de no mêÂ¡ximo 2 MB por recurso. Busca os arquivos auxiliares na origem da pêÂ¡gina final. User-Agent: `negocio-no-chatgpt-checador/1.0`. Arquivos que atingem o limite de leitura remota sêÂ£o recusados para evitar anêÂ¡lise truncada.

A nota de 0 a 100 êÂ© uma heurêÂ­stica do kit: acesso 30, JSON-LD 20, têÂ­tulo/descriêÂ§êÂ£o 15, contato/localizaêÂ§êÂ£o 20, texto visêÂ­vel 10 e llms.txt opcional 5. Os critêÂ©rios de cada grupo precisam ser atendidos juntos. A ausêÂªncia de robots.txt libera; falha ao consultêÂ¡-lo êÂ© informada como nêÂ£o verificado. GPTBot e ChatGPT-User sêÂ£o informativos e nêÂ£o descontam pontos. Bloquear GPTBot (treino) nêÂ£o tira o site da busca.

Para localizaêÂ§êÂ£o, use cidade do JSON-LD tambêÂ©m no texto visêÂ­vel, CEP ou um formato explêÂ­cito como `Cidade: Joinville` ou `Joinville/SC`. O checador nêÂ£o reconhece todas as cidades automaticamente. Reconhece tipos comuns de negêÂ³cio listados no inêÂ­cio do cêÂ³digo; nêÂ£o baixa o catêÂ¡logo schema.org. NêÂ£o verifica CSS externo, renderizaêÂ§êÂ£o de JavaScript ou liberaêÂ§êÂ£o de IPs no servidor/CDN. JSON-LD e llms.txt nêÂ£o têÂªm efeito em posiêÂ§êÂ£o confirmado; llms.txt êÂ© opcional e nêÂ£o hêÂ¡ garantia de efeito.

O programa retorna cêÂ³digo 0 quando consegue ler a pêÂ¡gina, mesmo com nota baixa, e 2 quando nêÂ£o consegue. Em `--json`, os resultados e os erros sêÂ£o JSON. Os dados dos exemplos sêÂ£o todos inventados; nêÂ£o use seus contatos como dados reais.

Isso deixa o site fêÂ¡cil de ler para a IA. NêÂ£o garante posiêÂ§êÂ£o: quem escolhe o que aparecer êÂ© o ChatGPT.

## Testes sem rede

```bash
python3 testes/run.py
```

Os testes bloqueiam conexêÂµes de rede e cobrem geraêÂ§êÂ£o, validaêÂ§êÂ£o, horêÂ¡rios, HTML, robots.txt, limites de leitura e redirecionamento com respostas simuladas.

Guia completo: https://inematds.github.io/negocio-no-chatgpt/guia/

## Kits que combinam

- [site que vende](https://inematds.github.io/site-que-vende/guia/)
- [atendimento de leads](https://inematds.github.io/atende-leads/guia/)

LicenêÂ§a MIT, 2026 INEMA. VersêÂ£o 1.0.0.

**grêÂ¡tis no inema.club, direto na internet**

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>