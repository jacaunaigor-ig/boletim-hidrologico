# Boletim Hidrológico

Boletim hidrológico da Defesa Civil do Amazonas, em um único arquivo HTML (`index.html`), com mapa, gráficos de cotas e marcadores agrupados por município.

> A plataforma completa e atual, com todos os módulos, está em [cemoa-centro-operacoes](https://github.com/jacaunaigor-ig/cemoa-centro-operacoes). Este repositório guarda a versão do boletim em HTML único.

## Tecnologias

- HTML, CSS e JavaScript, sem etapa de compilação
- [Leaflet](https://leafletjs.com/) 1.9.4 e Leaflet.markercluster 1.4.1 para o mapa
- [Chart.js](https://www.chartjs.org/) 4.4.4 com o plugin de anotações, para gráficos de cotas e limiares
- [Supabase](https://supabase.com/) (supabase-js 2) para persistência

## Como abrir

Abra `index.html` no navegador, ou sirva a pasta com qualquer servidor estático:

```bash
python3 -m http.server 8000
```

Depois acesse `http://localhost:8000`.

## Observações

- A chave que aparece no código é a chave pública (`anon`) do Supabase, própria para uso no navegador. A proteção dos dados depende das políticas de acesso (RLS) do projeto no Supabase.
- As informações do boletim não substituem os avisos oficiais da Defesa Civil, da ANA/SGB, do CEMADEN e do INMET.

## Autor

Igor Jacaúna, geólogo. [LinkedIn](https://www.linkedin.com/in/igor-jacauna)
