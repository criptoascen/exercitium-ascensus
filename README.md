# Exercitium Ascensus

App de treino em português, com visual romano. Roda no navegador do celular e pode ir para a tela inicial.

- Fichas de treino com nome, cada uma com seus treinos (A, B, C, D) em versão academia e casa
- Um exercício por vez, com desenho, instruções, carga, repetições e descanso
- Lista com todas as séries do treino numa tela só, já preenchida com o último treino, para lançar depois de feito
- Treino em andamento guardado a cada toque: se a página fechar, dá para retomar de onde parou
- Carga máxima por exercício, calendário, evolução e medidas
- Sugestão de carga, calculadora de anilhas, meta por exercício, drop-set e falha, anotações e semana leve
- Treino curto de 30 minutos, descanso ajustável e tela acesa durante o treino
- Mapa do corpo da semana, medalhas, resumo do mês e cartão para compartilhar

Guia ilustrado: [Exercitium Ascensus - Guia de uso.pdf](Exercitium%20Ascensus%20-%20Guia%20de%20uso.pdf)

## Onde ficam os dados

Os treinos de cada pessoa ficam só no navegador dela. Nada é enviado para um servidor. Em **Fichas**, no fim da página, dá para baixar e restaurar uma cópia.

Dentro do Claude, o mesmo arquivo salva no banco de dados do artefato.

## Arquivos

- `index.html`: o app inteiro, sem etapa de compilação. Biblioteca de exercícios em `B`, fichas padrão em `BASE`.
- `cena.jpg` e `moeda.webp`: a pintura do topo e a moeda das medalhas. A página precisa dos dois.
- `desenhos.js`: os desenhos embutidos. Os originais recortados estão em `desenhos/`.
- `acervo-everkinetic/`: todos os desenhos originais, como base para novos exercícios.
- `sw.js` e `manifest.webmanifest`: instalação no celular e uso sem internet.

## Testar no computador

```
python3 -m http.server 8000
```

Depois, abra http://localhost:8000.

## Créditos

Desenhos dos exercícios: [Everkinetic](https://github.com/everkinetic/data), licença [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), recortados e reduzidos. Os arquivos de `desenhos/` e `desenhos.js` seguem essa mesma licença.

Pintura do topo (`cena.jpg`): gerada por IA no Canva. Moeda das medalhas (`moeda.webp`): desenhada por código.

As instruções são educativas e não substituem um profissional.
