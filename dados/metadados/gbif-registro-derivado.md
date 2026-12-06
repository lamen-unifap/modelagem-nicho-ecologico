# Registro do conjunto derivado no GBIF

O livro usa registros do GBIF obtidos pela API pública, sem DOI de download. Para atribuir os conjuntos de origem, registre um **conjunto derivado** (*derived dataset*) no GBIF. O registro gera um DOI que cita os conjuntos de origem e contabiliza o uso para os publicadores.

## O que entra no registro

`gbif-registro-derivado.csv` lista as chaves dos conjuntos (`datasetKey`) e a quantidade de registros de cada um. Os números somam **5.285 registros únicos de 41 conjuntos**. Cada registro foi contado uma vez, pela chave GBIF, nas três consultas usadas no livro:

| Consulta | Capítulos | Registros consultados |
|---|---|---:|
| Amostra de trabalho (cinco anos, 2001–2025) | 4, 7 (sequência histórica) e seguintes | 472 |
| Consulta CC0 validada | 6, 7 e 8 | 57 |
| Base ampliada, incerteza de 1–5 km | Caso integrado (*caso-v071*) | 5.244 |

As contagens incluem registros consultados e depois descartados pela limpeza, porque todos foram acessados para produzir as tabelas e figuras. A tabela foi gerada a partir das respostas arquivadas localmente. Este arquivo traz apenas contagens agregadas, sem coordenadas.

## Como registrar

1. Entre na sua conta em <https://www.gbif.org/derived-dataset/register>.
2. Preencha:
   - **Título:** Registros de *Ramphastos tucanus* usados no livro "Modelagem de Nicho Ecológico e Distribuição de Espécies"
   - **Descrição:** Registros de ocorrência obtidos pela API do GBIF entre 24 e 26 de novembro de 2026 para os exemplos, as práticas e o estudo de caso do livro (LAMEN/UNIFAP). Inclui a amostra de trabalho, a consulta CC0 validada e a base ampliada do caso integrado.
   - **URL de origem:** <https://lamen-unifap.github.io/modelagem-nicho-ecologico/>
   - **Conjuntos relacionados:** envie `gbif-registro-derivado.csv`.
3. Depois do registro, cite o DOI do conjunto derivado no expediente, no Capítulo 6 e no caso integrado, ao lado das citações por conjunto de `resultados/caso-v071/gbif-atribuicoes.csv`.
