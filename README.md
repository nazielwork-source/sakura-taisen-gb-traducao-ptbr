# sakura-taisen-gb-traducao-ptbr
Tradução não oficial para o português do Brasil de Sakura Taisen GB (サクラ大戦GB, Game Boy Color, SEGA / Media Factory / RED, 2000).
Tradução e hacking: Nahka (2026).

O que está traduzido
Roteiro completo: cerca de 20.700 textos (diálogos, perguntas, escolhas e narrações).
Menus e interface: título, opções, salvar e carregar, inventário e descrições de itens, agenda semanal, barra de status do mapa (data, período e nome dos cômodos), tela de coleção, toca-discos, créditos e mensagens de erro de cabo link.
Gráficos: logo e subtítulo, botões do título, cartão do dia, telas de resultado, HUD e títulos dos minijogos, tela de dispensa e botão noturno ("Ronda").
Fonte de largura variável (VWF): texto proporcional, com acentos e quebra automática de linha.
Emblema: a plaquinha de quem fala sem rosto ganhou o emblema completo da Divisão da Flor.
Como aplicar o patch
Tenha a ROM original japonesa (.gb/.gbc, 4 MB) do seu próprio cartucho. A ROM não é distribuída aqui.
Cabeçalho: SAKURA GB, código BRJJ.
CRC32 EF503D50, SHA-1 4e30a9b06b5048449057376c8f37b3f687fabd18.
Baixe o arquivo .ips em Releases.
Aplique o patch com um programa como Floating IPS (Flips) ou Lunar IPS. A ROM resultante tem 8 MB.
Jogue em emulador de Game Boy Color (mGBA, SameBoy, BGB etc.) ou em hardware com flashcart.

O jogo é só para Game Boy Color. O aviso para consoles antigos continua em japonês, porque só aparece num Game Boy comum.

Glossário e estilo
Sem honoríficos (-san, -kun etc.).
Tom casual e brasileiro; cada personagem fala do seu jeito:
Íris: chama o protagonista de "maninho".
Kanna e Kohran: usam "cê", "tô" e "sô".
Sumire: formal e esnobe.
Maria: calma.
Termos fixos:
花組 → Divisão da Flor
帝国華撃団 → Trupe de Assalto Imperial (abreviado "Trupe")
帝国歌劇団 → Companhia de Teatro Imperial
Problemas conhecidos
A partida inteira (dia 30 e finais) não foi testada de ponta a ponta.
Alguns nomes na coluna da direita do inventário aparecem cortados na tela inicial, como no original. A lista rola e mostra o nome inteiro.
Telas de depuração, o adaptador de TV e uma variante do aviso de apagar dados continuam em japonês.
Relate qualquer texto cortado, glifo estranho ou travamento em Issues, com uma captura de tela e o ponto do jogo.
Como foi feito

Ferramentas escritas do zero em Python (extração e reinserção do roteiro, recompressão de gráficos, fonte VWF em assembly SM83 e um emulador de Game Boy Color com depurador para testes). Tudo parte de scripts: a ROM traduzida é reconstruída a partir da original, sem editar bytes à mão.

Aviso legal

Projeto de fãs, sem fins lucrativos e sem relação com SEGA, Media Factory ou RED. Sakura Taisen é marca dos respectivos detentores. Este repositório contém apenas o patch; para usá-lo é necessário ter a ROM original.
