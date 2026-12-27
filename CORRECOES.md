# Correções

O texto parte de uma digitalização da Bíblia do Padre Manuel de Matos Soares (1956), disponível publicamente em [Dancrf/biblia-db](https://github.com/Dancrf/biblia-db). O texto foi revisto, corrigido e atualizado.

## O que foi feito

- **Acordo Ortográfico de 1990**, como se aplica em Portugal: `Egipto → Egito`, `acção → ação`, `baptismo → batismo`, `óptimo → ótimo`, `recto → reto`. Mantêm-se `facto`, `pacto` e `tacto`, onde a consoante se lê.
- **Formas de Portugal** em vez das brasileiras: `demônio → demónio`, `Gênesis → Génesis`, `Crônicas → Crónicas`, `conosco → connosco`.
- **Erros da digitalização**: acentos antigos (`sòmente → somente`, `vêem → veem`), trema (`cinqüenta → cinquenta`), acentos em falta (`discipulos → discípulos`), gralhas (`fllho → filho`, `die Israel → de Israel`) e hífenes soltos.
- **Remissões para notas** (`(ver nota)`): 1722 foram retiradas, porque as notas não fazem parte do texto digitalizado.
- **Versículos repetidos**: a fonte repete alguns (por exemplo Js 8,9); fica a cópia corrigida.
- **Versículos fora do sítio**: em Esd 6 a fonte trazia uma cópia de Esd 4,9–24, que foi retirada (os verdadeiros 6,9–13 foram acrescentados, ver abaixo); 1Cr 10,26 passou para 1Cr 11,26; os versículos Est 1,12, Dn 2,28 e Os 11,1, partidos em dois (nos dois primeiros com as metades trocadas), foram reunidos como estão na edição de 1956.
- **Notas da margem no lugar do versículo**: em Sl 68,10 e 2Cor 9,6 a digitalização tinha apanhado a nota da margem; o texto foi reposto a partir da edição de 1956.
- **Palavras repetidas e gralhas**: Dt 3,2; 1Sm 16,4; 2Sm 6,19; 2Rs 7,13; Tb 14,17; Mt 5,37 e Mc 15,21 foram repostos como estão na edição de 1956. Em Js 15,5; Ez 6,3; Ez 26,16 e Jo 3,20 a repetição já vem na edição impressa, e foi corrigida.
- **Versículos que a digitalização perdeu**: Js 24,19; Rt 1,19; Esd 6,9–13; Jt 8,4; Jó 3,24; Jó 18,12; Jó 34,18; Jr 1,15; Fl 2,29; 3Jo 1,3 foram transcritos da [edição de 1956 digitalizada no Internet Archive](https://archive.org/details/biblia_sagrada_-_pe_matos_soares_202307), com a ortografia atualizada. Em Jó 34 foi retirado um segundo versículo 20 («Deus não teme os grandes»), que era uma nota de rodapé.

No total: **477 formas diferentes alteradas, em 2 713 ocorrências**. A lista completa, com contagens, está em [docs/ortografia.md](docs/ortografia.md).

## O que ainda está em revisão

- Há **570 palavras** que o corretor ortográfico não reconhece (a maioria são termos bíblicos legítimos, como *siclo*, *éfode* ou *hissopo*; algumas podem ser erros por apanhar). A lista está em [docs/por-rever.md](docs/por-rever.md). Se encontrares um erro, abre uma *issue*.
- **Sem notas de rodapé**: a digitalização não as inclui.
- **Numeração**: a da edição tem saltos (por exemplo em Provérbios).
