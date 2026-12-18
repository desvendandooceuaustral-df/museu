# Relatório de teste responsivo

**Projeto:** Museu de Ciências Desvendando o Céu Austral  
**Data da revisão:** 18 de dezembro de 2026  
**Versão testada:** `index.html` (versão HTML estática)

## Larguras verificadas

| Largura | Perfil aproximado | Resultado |
|---:|---|---|
| 320 px | celular compacto | Aprovado |
| 375 px | celular | Aprovado |
| 390 px | celular | Aprovado |
| 430 px | celular largo | Aprovado |
| 768 px | tablet | Aprovado |
| 1440 px | desktop | Aprovado |

Na página Visitação, as seis larguras foram verificadas com o calendário aberto. O `scrollWidth` do documento e do corpo correspondeu à largura do viewport em todos os tamanhos, sem rolagem horizontal. Não houve exceções JavaScript (`pageerror`).

## Verificações específicas do calendário mensal

- O calendário apresenta **um mês por vez**, com a semana de domingo a sábado e números dos dias em destaque.
- Os controles no canto superior direito permitem avançar e voltar entre janeiro e dezembro de 2027. Os botões ficam desabilitados nos limites do ano, sem navegar para meses inexistentes.
- A seleção inicial é dinâmica: antes de 2027, o site abre janeiro; durante 2027, abre o mês atual do navegador; depois de dezembro de 2027, abre dezembro. A seleção é atualizada ao carregar a página, na virada do mês (à meia-noite local) e quando o navegador retorna ao foco. A mudança automática foi simulada de maio para junho de 2027.
- A área inferior acompanha o mês selecionado e apresenta uma legenda com a explicação de cada cor, a descrição dos eventos e feriados daquele mês e as fases lunares com horário local.
- Os dados somam **44 eventos/feriados** e **49 fases principais da Lua**. A navegação foi percorrida de janeiro a dezembro e de volta; em cada mês, somente o cartão, os eventos e as fases correspondentes permaneceram visíveis.
- Os eventos mantêm as ações para abrir o Google Agenda e baixar `.ics`; as fases lunares também mantêm seus links para o Google Agenda.
- O arquivo anual iCalendar reúne 93 registros: 44 eventos/feriados e 49 fases lunares.

## Método e limites

Teste visual e funcional automatizado com Chromium/Playwright. O HTML foi carregado no contexto do navegador de teste e o painel Visitação foi ativado para exercitar a área do calendário. Foram verificadas as larguras de 320, 375, 390, 430, 768 e 1440 px, a navegação pelos 12 meses, os limites dos botões, as contagens de eventos/fases e a ausência de erros de JavaScript. As capturas estão em `docs/responsive-shots/`, incluindo `calendar-month-card-320.png`, `calendar-month-card-1440.png`, `calendar-month-legend-320.png` e `calendar-month-legend-1440.png`.

As tabelas longas mantêm regra CSS de rolagem própria (`.table-scroll`) para não expandirem a largura da página.

**Limite de validação:** a sintaxe TypeScript/TSX da aplicação React foi analisada pelo compilador TypeScript e não apresentou diagnósticos de sintaxe. O build de produção do Vite não foi executado porque o ZIP não inclui `node_modules` e as dependências não estão instaladas no ambiente. O teste visual/funcional do calendário descrito acima é da versão HTML estática.
