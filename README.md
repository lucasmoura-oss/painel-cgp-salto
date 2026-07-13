# Painel de Processos — CGP · IFSP Campus Salto

Catálogo dos fluxogramas de processos de pessoal do campus. Site estático: só HTML, sem
dependências externas, sem build. Cada fluxograma é um arquivo HTML independente; o
`index.html` é o painel que os cataloga e abre.

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| `index.html` | O painel (catálogo, busca, filtros, visualizador) |
| `estagio-probatorio.html` | CGP-01 — Estágio Probatório (Res. 14/2022 e 15/2022) |
| `avaliagov-ep.html` | CGP-02 — AvaliaGov EP (Decreto 12.374/2025, IN SGP/MGI 122/2025) |
| `progressao-merito.html` | CGP-03 — Progressão por Mérito (Res. 349/2008, Lei 15.141/2025) |
| `aposentadoria.html` | CGP-04 — Aposentadoria (processo SUAP) |

## Como incluir um fluxograma novo

1. Suba o arquivo HTML do novo fluxograma na raiz do repositório (`Add file → Upload files`).
   Use nome curto, sem acentos e sem espaços — por exemplo `licenca-capacitacao.html`.
2. Abra `index.html`, clique no lápis (`Edit`) e localize a lista `PROCESSOS`, no início do
   `<script>`.
3. Copie um bloco `{ ... }` inteiro, cole logo depois do último (atenção à vírgula entre eles)
   e edite os campos:

```js
{
  id:'licenca-capacitacao',            // identificador único, sem espaços (vira o link)
  codigo:'CGP-05',                     // código sequencial da ficha
  titulo:'Licença para Capacitação',
  area:'progress',                     // um dos ids definidos em AREAS
  resumo:'Uma ou duas frases sobre o que o fluxograma resolve.',
  base:['Lei nº 8.112/90, art. 87'],   // base legal (aparece no rodapé da ficha)
  atores:['CGP','Chefia imediata','Servidor'],
  atualizado:'Atualizado em 07/2026',
  chaves:'licenca capacitacao afastamento curso',  // termos extras para a busca
  arquivo:'licenca-capacitacao.html'   // nome exato do arquivo enviado no passo 1
}
```

4. `Commit changes`. O site atualiza em cerca de um minuto.

Para criar uma área nova (uma cor e uma aba de pasta diferentes), acrescente uma linha na
lista `AREAS`, logo acima, e use o `id` dela no campo `area` da ficha.

## Observação

Conteúdo público, de apoio ao servidor. Não incluir dados pessoais de servidores nos
fluxogramas — o repositório e o site são visíveis na internet.
