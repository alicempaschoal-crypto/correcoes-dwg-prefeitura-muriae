VERSÃO DO PROMPT: v2 — 17/12/2026 (Partes 1 a 4 consolidadas + retomada, progresso e checagens de fonte/xref)

Leia tudo antes de começar. Trabalhe de forma 100% autônoma: NÃO me faça perguntas e NÃO mexa na tela/mouse/teclado. Se houver dúvida, escolha a opção mais segura, siga em frente e registre no relatório. Responda sempre em português.
Ordem de execução: Parte 0 → Parte 1 → Parte 2 → Parte 3 → Parte 4 → Revisão final. As Partes 3 e 4 NÃO alteram o desenho: só conferem e apontam.
Um erro numa parte NÃO cancela as outras: registre e siga para a próxima parte que não dependa dela.

==================================================================
PARTE 0 — PROGRESSO E RETOMADA
==================================================================
- Antes de tudo, veja se já existe D:\CLIENTES 2026\Ariany e Vinicius\Correcao Prefeitura 16-12-2026\PROGRESSO.txt. Se existir, uma execução anterior foi interrompida: leia, NÃO refaça o que está marcado como concluído (confira pelos hashes), e continue do próximo passo. Nunca sobrescreva arquivos da execução anterior.
- Durante todo o trabalho, ao terminar cada passo, acrescente uma linha no PROGRESSO.txt: data/hora · parte/passo · OK/ERRO · arquivo gerado. Assim, se a sessão ou o notebook cair, dá para retomar (e eu acompanho pelo celular).
- Se eu mandar mensagem no meio do trabalho, responda curto com o passo atual e continue.

==================================================================
PARTE 1 — CONFIGURAÇÃO PERMANENTE (faça primeiro, uma vez só)
==================================================================
1. Permissões. Crie ou atualize D:\CLIENTES 2026\.claude\settings.local.json com:
   - "defaultMode": "acceptEdits"
   - "allow" para: Read, Edit e Write em D:\CLIENTES 2026\**, C:\Users\*\Downloads\**, C:\Users\*\Desktop\** e C:\Users\*\Documents\**; leitura em C:\Program Files\Autodesk\**; Bash/PowerShell para: Get-ChildItem, Copy-Item, New-Item, Test-Path, Get-Content, Select-String, Get-FileHash, powercfg /change, e o accoreconsole.exe; WebFetch/WebSearch para consultar legislação (sapl.muriae.mg.leg.br, leismunicipais.com.br, muriae.mg.gov.br).
   - NÃO libere: apagar arquivos (Remove-Item/del/rm), mover/renomear originais, nada fora dessas pastas, nem o modo que pula todas as permissões.
   - Valide se o JSON está correto antes de seguir.
2. Regras fixas. Crie D:\CLIENTES 2026\CLAUDE.md com as regras permanentes do escritório:
   - Nunca alterar, mover ou apagar um DWG original: trabalhar sempre numa cópia.
   - Toda entrega vai para uma subpasta "Correcao ..." do cliente, com backup, resultado, prévias e RELATORIO.txt.
   - Nunca sobrescrever arquivo existente: se o nome já existir, acrescentar " (2)", " (3)"...
   - Trabalhar sem perguntas, registrar as dúvidas no relatório e responder em português.
   - AutoCAD só pelo accoreconsole (headless), nunca abrir a interface.
   - Revisões para a Prefeitura de Muriaé seguem a skill "revisor-prefeitura-muriae" (se disponível) e a calibração da analista.
3. Remote Control. Crie D:\CLIENTES 2026\iniciar-remote-control.bat com:
     cd /d "D:\CLIENTES 2026"
     claude remote-control
   Coloque um atalho para ele em shell:startup (pasta Inicializar do Windows), para a conexão com o celular abrir sozinha quando eu ligar o notebook. Não inicie um segundo remote-control agora, porque já tem um rodando.
4. Energia. Para o notebook não dormir na tomada: powercfg /change standby-timeout-ac 0 e powercfg /change hibernate-timeout-ac 0. Não mexa nas configurações da bateria. Se o comando for bloqueado, só registre.
5. Registre no relatório tudo o que foi configurado nesta parte.

==================================================================
PARTE 2 — TAREFA: correções da Prefeitura de Muriaé (Ariany e Vinicius)
==================================================================
LOCALIZAR OS ARQUIVOS
- DWG original: "Ariany_e_Vinicius_RV.dwg" (pode ter prefixo aleatório, ex.: "3ed2977a-Ariany_e_Vinicius_RV.dwg"). Procure em D:\CLIENTES 2026\ (com subpastas), depois em C:\Users\*\Downloads, Desktop e Documents. Se houver mais de um, use o mais recente pela data de modificação e liste os outros no relatório (caminho, data, tamanho).
- Script: "AJUSTE_ARIANY.lsp", nos mesmos lugares (mesma regra para duplicados). Se NÃO encontrar, pare a Parte 2 e escreva no relatório que ele não está no computador. Não reescreva de memória. (As Partes 3 e 4 ainda podem rodar sobre o DWG original, em modo só leitura, numa cópia.)
- Procure também, nas mesmas pastas, documentos do processo: matrícula do lote, certidão de numeração, guia do IPTU, RRT, PDF do projeto e o parecer/prints da análise da Prefeitura. Use-os nas Partes 3 e 4 e liste os que não encontrar.
- Confira se o arquivo não está aberto/bloqueado (existe um .dwl/.dwl2 ao lado do DWG = está aberto no AutoCAD). Se estiver, NÃO feche o AutoCAD: copie o arquivo assim mesmo (a cópia é só leitura do original) e registre o aviso.
- Antes de rodar, leia o .lsp inteiro e confira se ele faz o que está descrito abaixo. Se fizer algo além disso (apagar objetos fora da lista, purge, explode, audit/fix...), não rode: registre no relatório.

PASTA DE SAÍDA (crie se não existir)
D:\CLIENTES 2026\Ariany e Vinicius\Correcao Prefeitura 16-12-2026\
- "ORIGINAL - Ariany e Vinicius RV.dwg": cópia byte a byte do original. Confira o hash (Get-FileHash) e registre.
- "Ariany e Vinicius RV 02.dwg": resultado, salvo na MESMA versão de DWG do original.
- Prévias PDF/PNG, "RELATORIO.txt", "REVISAO PREFEITURA.txt", "PARECER LEGAL.txt" e os logs do accoreconsole.
- Trabalhe numa cópia de trabalho dentro dessa pasta, nunca no arquivo de origem. No final, confira de novo o hash do original para provar que ele não mudou.

OBJETIVO
Rodar o script na cópia, alterando SOMENTE o necessário e preservando blocos, layers, linhas, cotas, estilos de texto e tipografia. Não converta para DXF, não recrie o desenho e não rode PURGE, AUDIT, OVERKILL ou EXPLODE.

O QUE O SCRIPT FAZ (lote 230,02 m², TE-1, TO máx. 75%, CA máx. 1,50)
- Textos (modelo + carimbo no Layout1): 167,50 → 145,85 m² | 70,35 → 60,78 | 139,20 → 148,77 | 0,605 → 0,647 | 72,8% → 63,4% | carimbo 0,61 → 0,65 | "(CIRCULAÇÃO E GARAGEM)" → "(GARAGEM)" | "PROJEÇÃO DA EDIFICAÇÃO" → "PROJEÇÃO DA COBERTURA". Inclua textos dentro de blocos, atributos e MTEXT com formatação.
- Quadro de áreas: a hachura "computável" passa a ser o pavimento inteiro (sai a faixa da circulação).
- Copia a polilinha da projeção da cobertura (layer "Projeção", handle 224EA0) para a planta do térreo e para a situação, fechada, e refaz a hachura da situação (handle 235758) com o contorno real do telhado, mesmo padrão, escala e layer.
- Legenda "projeção da cobertura = 145,85m²" no térreo, copiando o estilo do texto 22476E.
- NÃO mexer na área construída 209,55 m² nem no erro "CONTRUÍDA" do quadro grande. Só avisar no relatório.

COMO EXECUTAR
1. Procure o accoreconsole.exe em C:\Program Files\Autodesk\AutoCAD *\ (se houver várias versões, use a mais nova). Rode headless na cópia de trabalho:
   accoreconsole.exe /i "<cópia>.dwg" /s "<pasta de saída>\roda.scr" /l pt-BR
   Use caminhos completos entre aspas. Salve a saída do console num .log, com tempo-limite de 10 minutos.
2. roda.scr: carrega o .lsp (troque as barras invertidas do caminho por "/"), executa AJUSTE_ARIANY, responde os 2 pontos pedidos e salva com _QSAVE ou _SAVEAS na mesma versão.
3. Os 2 pontos: canto inferior esquerdo EXTERNO do lote na COBERTURA e o mesmo canto no TÉRREO. Descubra os dois lendo o DWG: rode antes um .scr/.lsp só de leitura no accoreconsole que lista as linhas e polilinhas do lote em cada planta (layers de divisa/lote, coordenadas). Escolha o vértice de menor X+Y do contorno externo de cada planta e confira se a diferença entre os dois pontos bate com o deslocamento entre as plantas. Registre os pontos e o raciocínio.
4. Se o script pedir algo diferente do esperado, travar ou der erro: pare, guarde o log e registre. Não invente respostas.
5. Se houver layer travada (locked) ou congelada que impeça a edição, NÃO destrave: registre quais são e o que não foi feito.
6. Se a cópia de trabalho ficar corrompida ou parcial, descarte e recomece de uma nova cópia do backup. No máximo 2 tentativas.
7. Antes da edição, num passo só de leitura, liste: versão do DWG, xrefs (anexadas/faltando), fontes SHX/TTF faltando e estilos de texto usados. Se faltar fonte ou xref, NÃO troque estilo nem fonte: siga, e avise que a prévia em PDF pode mostrar fonte substituta, mas o DWG mantém a original.
8. Se NÃO houver accoreconsole: não abra o AutoCAD. Deixe tudo organizado na pasta de saída e escreva no relatório "precisa rodar manualmente: APPLOAD → AJUSTE_ARIANY".

CONFERÊNCIA OBRIGATÓRIA
- Rode um segundo .lsp só de leitura no resultado e liste no RELATORIO.txt cada alteração: handle, layer, texto antes → depois.
- Busque no modelo e em TODOS os layouts (inclusive blocos e atributos) os valores antigos 167,50; 70,35; 139,20; 0,605; 72,8%; 0,61 (no carimbo) e "CIRCULAÇÃO E GARAGEM". O resultado tem que ser zero. Liste o que sobrar.
- Confirme que as contagens de layers, blocos, estilos de texto e cotas antes/depois são iguais (diferença esperada: só os objetos novos de projeção, hachura e legenda).
- Gere prévias PDF (plot "DWG To PDF.pc3") e PNG da cobertura, térreo, situação, quadro de áreas e carimbo. Se não der para recortar por região, plote o Layout1 inteiro e, se possível, converta o PDF em PNG.
- Cheque o alinhamento da projeção no térreo e na situação contra paredes e divisas: compare as coordenadas dos vértices e registre o desvio máximo em cm. Acima de 1 cm, sinalize como "VERIFICAR".
- Confira as contas: CA = 148,77 ÷ 230,02 = 0,647 (circulação NÃO é descontada em unifamiliar; garagem fica fora do CA) e TO = 145,85 ÷ 230,02 = 63,4%.

==================================================================
PARTE 3 — REVISÕES DO TRABALHO E DO PROCESSO
==================================================================
3A. AUTORREVISÃO DO PRÓPRIO TRABALHO
- Reabra o "Ariany e Vinicius RV 02.dwg" (só leitura, pelo accoreconsole) e confira item por item da Parte 2: cada troca de texto, a hachura computável, a projeção no térreo e na situação, a hachura 235758 refeita e a legenda nova.
- Recalcule TO e CA a partir dos números que estão NO DESENHO, não só no script. Se algo não fechar, marque "VERIFICAR".
- Confira se o mesmo número aparece igual em todos os lugares (quadro de áreas, quadro grande, carimbo, situação, legendas): 145,85 | 60,78 | 148,77 | 0,647 / 0,65 | 63,4%.
- Confira se a área da polilinha da projeção copiada (calculada pela geometria) dá 145,85 m². Registre a diferença.

3B. PONTOS JÁ COBRADOS PELA ANALISTA NESTE PROCESSO (análise de 12/11/2026 e seguintes)
Gere "REVISAO PREFEITURA.txt" (e PDF com nuvens/notas, se possível), cada apontamento com: onde · o que está errado · como corrigir · base · gravidade (🔴 / 🟡 / 🔵).
  1. Projeção da cobertura indicada no térreo e na situação, e se o BEIRAL entra na TO. Meça a projeção com e sem beiral e mostre as duas TOs (o limite é 75%).
  2. Área construída "conforme a projeção da cobertura": compare 209,55 m² com o que o desenho mede. NÃO altere: só aponte se divergir e explique.
  3. Circulação NÃO descontada do CA (unifamiliar). Confira se não sobrou nenhum texto ou nota dizendo o contrário.
  4. Zoneamento: o portal tinha ZR-1 e o analista pediu revisão para SE-1. Veja o que a prancha diz e aponte se estiver divergente.
  5. Nº predial, CEP e logradouro iguais no carimbo e nos textos da prancha. Liste o que está escrito, para eu conferir com a certidão de numeração e as etapas 4 e 6 do portal.
  6. Cotas do lote: o MESMO polígono no térreo, na cobertura e na situação. Meça os 4 lados e a área pela geometria em cada planta, compare com as cotas escritas (procure cota com texto sobrescrito) e com 230,02 m² (e com a matrícula, se encontrada). Diferença ≥ 5 cm vira 🟡, com tabela; divergência com a matrícula vira 🔴.
  7. Altura de todos os muros de divisa indicada na planta do térreo e no corte, com valores iguais entre plantas e cortes.
  8. Nota de acesso ao subsolo/talude no corte, se houver subsolo.
  9. Erro "CONTRUÍDA" no quadro grande: apontar, não corrigir.
  10. Textos ou hachuras antigos esquecidos de versões anteriores e outros erros de digitação.

3C. CONTROLE DE REVISÃO DA PRANCHA
- Veja se o carimbo do Layout1 tem campo ou tabela de revisão (Rev./data/descrição). NÃO preencha: só informe se existe e sugira o texto, ex.: "R02 – 16/12/2026 – Correções da análise da Prefeitura (TO, CA, projeção da cobertura)".
- Liste os arquivos da pasta de saída com data e hash, para eu saber exatamente qual versão vai para o protocolo.

3D. ROTEIRO PARA O APROVA DIGITAL (só valores, sem acessar o portal)
- Etapa 9 (Quadro de Áreas – SisObra): área do terreno, área de acréscimo/final, conforme o desenho corrigido.
- Etapa 10 (Parâmetros): TE-1 | área computável para o CA | CA | área da TO | TO %.
- Lembre no relatório: se alguma área mudar, a RRT precisa ser atualizada antes do reenvio; e a pendência do DEMSUR/loteador (Termo de Recebimento) não depende do projeto: avisar cliente e loteador.

==================================================================
PARTE 4 — CONFORMIDADE LEGAL COMPLETA (tudo o que o analista lê antes de abrir o projeto)
==================================================================
Objetivo: revisar o projeto corrigido como um analista da Secretaria de Urbanismo de Muriaé, cobrindo TODA a legislação aplicável, e não só o que a analista já apontou.

REGRAS DE OURO
- Toda exigência precisa ter fonte (lei + artigo). Sem fonte confirmada = "CONFIRMAR", nunca "certo". Não invente artigo, número ou índice.
- Pesquise a versão vigente nas fontes oficiais antes de afirmar: SAPL da Câmara (sapl.muriae.mg.leg.br), Leis Municipais (leismunicipais.com.br, Muriaé) e site da Prefeitura (muriae.mg.gov.br). Registre, para cada lei, a data/versão consultada. Se não conseguir acessar, use o que está abaixo e marque "não verificado online".
- Hierarquia: lei federal > estadual > municipal. Entre municipais: a mais nova e mais específica. Conflito sem solução: cite as duas, recomende a mais restritiva e marque "confirmar com a analista".
- Gravidade: 🔴 impeditivo · 🟡 ajuste provável · 🔵 recomendação. A prática já confirmada da analista de Muriaé manda na gravidade (item 9).
- Se a skill "revisor-prefeitura-muriae" estiver disponível, leia TODOS os arquivos de referência dela (checklist, legislação municipal, federal/estadual/NBR, hierarquia, modelo de parecer, autorrevisão) e siga as Fases 0 a 4 dela. O que está abaixo é o mínimo, caso ela não esteja.

ENQUADRAMENTO (preencher primeiro, lendo a prancha)
Natureza (construção nova), uso (residencial unifamiliar), TE-1, zona (prancha × portal ZR-1 × pedido de revisão para SE-1), lote 230,02 m², testada, nº de pavimentos, altura, área construída, se há declive/talude/subsolo, se o terreno é baixo/alagadiço, largura da rua, se é lindeiro à BR-116/BR-356. Declare o que foi lido e o que foi suposto.

1. CÓDIGO DE OBRAS — Lei 1.232/1987 (alterada pelas Leis 3.461/2007, 5.401/2017, 6.085/2021, 7.134/2024 e 7.178/2025)
- REVOGADOS pela Lei 7.178/2025 (NUNCA cobrar como exigência da Prefeitura): arts. 4º, 5º, 23–27, 30–36, 42–51, 53–55, 57–65, 67–72, 80–83, 100–119 (cômodos mínimos, ventilação, escadas internas etc. passam a ser responsabilidade do RT).
- Art. 7º §6º: a Prefeitura analisa só os ASPECTOS EXTERNOS (parâmetros do lote e direito de vizinhança).
- Art. 6º, peças mínimas: I situação; II planta de cada pavimento ≥ 1:100; III fachadas com nivelamento do logradouro; IV elevação do gradil; V cortes transversal e longitudinal; VI diagrama de cobertura; VII contenção (se houver); VIII drenagem (se houver); IX detalhe da entrada de veículos, sem degrau na calçada; X documento de propriedade; XI topografia (quando for o caso); XII NOTA ASSINADA DO RT atestando os aspectos internos. §1º ABNT. §2º carimbo com proprietário, autor + CAU, assinaturas, lote, quadra, zona e TE. §4º cota de inundação, se o terreno for baixo.
- Art. 6º-A: implantação com afastamentos às divisas; perímetro de todos os andares; quadro de áreas + demonstrativo LUOS/PDP; quadro SisObras; quadro BCI (modelos do Município).
- Art. 10 §2º: pedido assinado pelo proprietário E pelo RT. Art. 10-A: responsabilidade interna do RT.
- Art. 20: afastamento frontal medido normal ao alinhamento, pelo corpo mais avançado; saliência ≤ 0,25 m não conta. Art. 21: recuo frontal ajardinado.
- Art. 22: construção na divisa SEM beiral jogando água no vizinho e SEM aberturas.
- Art. 28: afastamento ≥ 1,50 m de maciço de corte/aterro. Art. 29: áreas fechadas com escoamento pluvial.
- Arts. 37–41: pé-direito residencial 2,80 m (2,60 m em cômodo ≤ 30 m² nas condições do artigo).
- Art. 52: garagem ≥ 10,00 m², lado menor ≥ 2,50 m. Art. 56: girau proibido em habitação.
- Art. 73: lote de parcelamento aprovado. Art. 74: muros de divisa ≥ 1,80 m, com altura indicada. Art. 75: gradil na frente.
- Art. 76: passeio com declividade ≥ 1% para a sarjeta; rebaixo de meio-fio ≤ 3,00 m × 0,50 m; nenhum degrau ou rampa no restante do passeio.
- Art. 77: pluvial para a sarjeta por baixo do passeio (nunca no esgoto); condutores ≥ 72 cm² por 50 m² de cobertura; taludes 1:1; nível do térreo pelo centro geométrico do terreno; arrimo com drenagem.
- Arts. 84–91: início de obra, RRT de execução, alterações só com autorização, habite-se.

2. LUOS — LC 5.441/2017 (Anexo III alterado pela Lei 7.162/2024; verificar o PL 56/2025)
- Zona: conferir a zona real do lote (guia do IPTU, mapa vigente, art. 30 das ruas reclassificadas). O portal estava ZR-1 e a analista pediu revisão para SE-1. SE-1 é Setor Especial (preservação/patrimônio/ambiental): verifique se TE-1 é permitido em SE-1 e se SE-1 tem índices ou restrições próprias. Se não achar a fonte, marque 🟡 "CONFIRMAR com a Secretaria / Consulta Prévia".
- Anexo II: TE-1 permitido em todas as ZR e ZC. Conferir também SE-1.
- Anexo III / calculadora: TE-1 com TO 75% (confirmado em 22/09/2026; a tabela de 2017 dizia 70%), CA 1,50, frontal 1,50 m, 1 vaga (0 se < 60 m²), lote novo ≥ 200 m² × 10 m de testada. Tente ler a Lei 7.162/2024 para confirmar.
- Art. 17: terreno alagadiço (piso ≥ 0,20 m acima da cota de inundação); terreno abaixo do meio-fio (esgoto aprovado pelo DEMSUR); declividade > 30%.
- Art. 18, par. único: laterais não exigidas em TE-1, salvo vão voltado para a divisa (combinar com CC 1.301).
- Art. 20: não computáveis no CA (garagem sim; circulação NÃO em unifamiliar); VI altura na divisa ≤ 6,00 m em zona residencial; VIII pé-direito > 5,50 m conta +50%; X garagem no alinhamento; XI BR-116/356 (DNIT); XII rua < 7 m = máx. 2 pavimentos, < 9 m = máx. 4; XIV sobre o recuo frontal só varanda/sacada até 60% do afastamento.
- Art. 38: ampliação de TO em até 10% é exceção, nunca contar com ela.
- Anexo VI (glossário): área total edificada medida EXTERNAMENTE; TO = projeção horizontal ÷ lote; CA = área líquida ÷ lote; afastamento = menor distância, normal à divisa.
- Contas que devem fechar pelo desenho: TO = 145,85 ÷ 230,02 = 63,4% (refazer com e sem beiral); CA = 148,77 ÷ 230,02 = 0,647 (total − garagem; sem descontar circulação).

3. PLANO DIRETOR — Lei 5.915/2019 (alterada por 5.936/2020, 6.031/2020, 6.461/2022, 6.831/2023, 7.208/2025)
- Verificar se o lote cai em zona especial, ZEIS, área de proteção ou outorga onerosa, e se o quadro precisa do "demonstrativo de atendimento ao PDP" (exigido pelo art. 6º-A, IV do Código). Sem fonte = "CONFIRMAR".

4. PARCELAMENTO — Lei 2.334/1999 (e alterações) + Lei federal 6.766/1979
- Lote de loteamento aprovado e registrado; matrícula individual do lote (não a matrícula-mãe); faixas non aedificandi; servidões. Lembre a pendência DEMSUR/loteador (Termo de Recebimento): ela não é do projeto, mas trava a liberação.

5. CÓDIGO DE POSTURAS — LC 2.358/1999
- Nada sobre o passeio além do permitido; toldos e marquises só em balanço; obra e material sem ocupar a via sem autorização.

6. LEGISLAÇÃO FEDERAL E ESTADUAL
- Código Civil arts. 1.299–1.313 (direito de vizinhança, que a Prefeitura analisa): art. 1.300, nada de água caindo no vizinho; art. 1.301, janela, terraço ou varanda a < 1,50 m da divisa (0,75 m em visão oblíqua) — mas ver a calibração sobre muro de divisa.
- Lei 12.378/2010: RRT do CAU (vale no lugar da "ART/CREA" do Código de 1987). RRT coerente com a área final; se a área mudou, RRT de substituição.
- Estatuto da Cidade (Lei 10.257/2001): só se houver outorga/EIV.
- CBMMG (Lei 14.130/2001, Decreto 47.998/2020, IT 01): residência unifamiliar em regra dispensada. Só confirmar o enquadramento.
- LBI/NBR 9050: não obrigatória em unifamiliar privada. No máximo 🔵.

7. NORMAS ABNT (o art. 6º §1º manda seguir a ABNT)
- NBR 6492:2021 (conteúdo das peças, norte, níveis, cotas), NBR 16752:2020 (formato, carimbo, nº da folha, revisão), NBR 16861:2020 (linhas: projeções em tracejado, hierarquia de espessuras), NBR 10844 (calhas e condutores), NBR 15575 (desempenho: interno, só 🔵).

8. CHECKLIST DE PEÇAS E QUADROS (marque cada item OK / FALTA / ERRADO / N.A. / NÃO VERIFICÁVEL; nenhum item em branco)
Situação · implantação com afastamentos · planta de cada pavimento · perímetro dos andares · cortes transversal e longitudinal · fachadas · gradil · cobertura com caimentos, calhas e condutores com destino · entrada de veículos/rebaixo · passeio · contenção/talude · quadro de áreas + demonstrativo LUOS/PDP · quadro SisObras · quadro BCI · carimbo em TODAS as folhas (proprietário, autor + CAU, assinaturas, lote, quadra, zona, TE, endereço, escala, folha x/y, data, revisão) · nota de responsabilidade do RT assinada · norte · escalas · projeções tracejadas · linhas de corte · cotas até as divisas · níveis · nome e área dos ambientes · coerência entre peças (mesma medida em planta, corte e fachada; mesma área no quadro, carimbo, situação e portal).

9. CALIBRAÇÃO — prática já confirmada da analista de Muriaé (manda na gravidade)
- Só é 🔴 em unifamiliar: TO/CA estourados; frontal < 1,50 m; uso não permitido na zona; lote divergente da matrícula; água ou abertura na divisa; falta de documento de propriedade/RRT; nome do proprietário divergente.
- NÃO cobrado (🔵 ou nem apontar): zona/TE no carimbo; escala 1:100 em cortes e fachadas e 1:200 na situação; cotas de nível na fachada; garagem ≤ 30% da testada; distância até a esquina; planta de subsolo sem uso (mas deixar nota "sem acesso" no corte); janela < 1,50 m da divisa quando há muro de divisa cobrindo, com a altura indicada; perfil do terreno natural nos cortes; talude sem m².
- COBRADO neste processo: projeção da cobertura indicada; área construída conforme a projeção da cobertura; certidão de numeração; zoneamento contra o mapa vigente; circulação não descontada; altura de todos os muros de divisa (planta + corte); acesso ao subsolo esclarecido; medidas do lote × matrícula; área construída completa (todas as paredes).
- Ainda vale conferir (🟡): elevação do gradil; "VER DET" sem o detalhe; quadros SisObras/BCI; condutores pluviais com destino; matrícula com mais de 90 dias.

ENTREGA DA PARTE 4
- "PARECER LEGAL.txt" (e PDF marcado, se possível) na pasta de saída, nesta ordem: veredito em uma linha (✅ / 🟡 / 🔴 + contagem); enquadramento lido × suposto; apontamentos do mais grave ao mais leve (onde · o que está errado · como corrigir · lei/artigo · gravidade); tabela das leis consultadas (versão, data, fonte, se foi verificada online); o que não deu para verificar e o que preciso enviar (ex.: matrícula, certidão de numeração, mapa de zoneamento).

==================================================================
REVISÃO FINAL E ENTREGA
==================================================================
Autorrevisão antes de encerrar:
(a) nenhum artigo revogado citado como exigência; (b) nenhum item "não cobrado" marcado 🔴; (c) todo número recalculado pelo desenho; (d) cada apontamento com fonte; (e) os números iguais entre RELATORIO, REVISAO PREFEITURA e PARECER LEGAL; (f) hash do original igual ao do início. Corrija os RELATÓRIOS (nunca o desenho) se precisar.

RELATORIO.txt (nesta ordem)
1. Status geral: CONCLUÍDO / PARCIAL / NÃO EXECUTADO.
2. Configurações feitas (Parte 1).
3. Arquivos encontrados e usados (caminhos, datas, hashes), documentos do processo que faltaram, e prova de que o original não mudou.
4. Pontos de referência escolhidos e o porquê.
5. Lista de alterações (handle, antes → depois).
6. Resultado da busca por valores antigos.
7. Alinhamento da projeção (desvios).
8. Avisos: área construída 209,55 m² não alterada; erro "CONTRUÍDA" no quadro grande; layers travadas; qualquer dúvida e a decisão tomada.
9. O que eu preciso conferir ou fazer à mão.
10. Revisões: veredito ✅ pronto para reenviar · 🟡 reenviar após ajustes · 🔴 não reenviar ainda, com a contagem de apontamentos por gravidade (Partes 3 e 4) e os valores das etapas 9 e 10 do Aprova Digital.

AO TERMINAR
Me mande um resumo curto: status, onde estão os arquivos, veredito legal, os 3 pontos mais graves e o que eu preciso fazer à mão. Mande também uma notificação no celular, se for possível.
Depois do resumo, encerre sem apagar nada: deixe a pasta de saída, os logs, o PROGRESSO.txt e as cópias de trabalho (se a cópia de trabalho for igual ao resultado, pode só registrar isso — não apague).
Se eu responder depois pedindo uma correção, trate como nova versão: "Ariany e Vinicius RV 03.dwg", sempre a partir da RV 02, com a mesma regra (cópia, relatório, revisão).
