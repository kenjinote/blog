---
title: "O Amanhecer da Astronomia de Ondas Gravitacionais: Interferômetros a Laser Gigantes Capturando Ondulações do Espaço-Tempo e o Mistério da Criação do Universo"
description: "Um milagre 100 anos após a previsão de Einstein. A precisão de medição fenomenal do LIGO/Virgo/KAGRA e o futuro da astronomia multimensageira."
slug: "gravitational-wave-astronomy-laser-interferometry"
date: "2026-10-03T05:00:00+09:00"
categories: ["physics", "space"]
tags: ["astrophysics", "general-relativity", "gravitational-waves", "ligo"]
image: "eyecatch.jpg"
---

# O Amanhecer da Astronomia de Ondas Gravitacionais: Interferômetros a Laser Gigantes Capturando Ondulações do Espaço-Tempo e o Mistério da Criação do Universo

Desde o início da história registrada, a humanidade observa o universo com "olhos" que captam ondas eletromagnéticas: luz visível, ondas de rádio, raios X e outras. Em 2015, também ganhamos "ouvidos" para escutar um novo tipo de sinal cósmico: as ondas gravitacionais. Este artigo apresenta sua detecção direta, uma façanha histórica da física realizada 100 anos após a previsão de Einstein, a engenharia avançada que a tornou possível e o futuro da cosmologia aberto pela astronomia multimensageira.

---

## Capítulo 1: As Dúvidas de Einstein e a Teoria das Ondas Gravitacionais

O conceito de ondas gravitacionais deriva naturalmente da teoria da relatividade geral, concluída por Albert Einstein em 1915. Na relatividade geral, a gravidade é descrita como a "curvatura do espaço-tempo". Quando um objeto com massa acelera, a distorção do espaço-tempo ao seu redor se propaga no espaço como ondulações à velocidade da luz; este fenômeno é chamado de "ondas gravitacionais" (Gravitational Waves).

### A Aproximação de Campo Fraco das Equações de Einstein e a Derivação da Equação de Onda

As equações de Einstein são descritas da seguinte forma:
$$ R_{\mu\nu} - \frac{1}{2}g_{\mu\nu}R = \frac{8\pi G}{c^4} T_{\mu\nu} $$

Aqui, usamos a "aproximação de campo fraco" (Weak-field approximation), onde expressamos a métrica do espaço-tempo $g_{\mu\nu}$ como a soma do espaço-tempo plano de Minkowski $\eta_{\mu\nu}$ e uma pequena perturbação $h_{\mu\nu}$.
$$ g_{\mu\nu} = \eta_{\mu\nu} + h_{\mu\nu} \quad (|h_{\mu\nu}| \ll 1) $$

Sob essa aproximação, expandimos os símbolos de Christoffel e o tensor de Ricci $R_{\mu\nu}$ em primeira ordem em $h_{\mu\nu}$. Para simplificar os cálculos, definimos uma perturbação com traço reverso (Trace-reversed) $\bar{h}_{\mu\nu}$ da seguinte maneira:
$$ \bar{h}_{\mu\nu} \equiv h_{\mu\nu} - \frac{1}{2}\eta_{\mu\nu}h $$
Onde $h = \eta^{\mu\nu}h_{\mu\nu}$ é o traço de $h_{\mu\nu}$. A seguir, ao impor a condição de gauge de Lorentz (ou condição de gauge harmônica) $\partial^\nu \bar{h}_{\mu\nu} = 0$, as equações de Einstein se reduzem a uma equação de onda não homogênea extremamente simples.
$$ \Box \bar{h}_{\mu\nu} = -\frac{16\pi G}{c^4} T_{\mu\nu} $$
Aqui, $\Box = \eta^{\alpha\beta}\partial_\alpha\partial_\beta = -\frac{1}{c^2}\frac{\partial^2}{\partial t^2} + \nabla^2$ é o d'Alembertiano. No vácuo ($T_{\mu\nu}=0$), isso se torna a equação de onda $\Box \bar{h}_{\mu\nu} = 0$, demonstrando estritamente que a distorção do espaço-tempo é uma onda que se propaga à velocidade da luz $c$. Além disso, ao adotar o gauge transversal de traço nulo (Transverse-Traceless, TT), os graus físicos de liberdade se restringem a apenas dois modos de polarização independentes, $h_+$ e $h_\times$.

### A Derivação Rigorosa da Fórmula de Quadripolo

Na presença de uma fonte de ondas ($T_{\mu\nu} \neq 0$), podemos calcular a amplitude das ondas gravitacionais a grandes distâncias integrando a equação de onda não homogênea usando a função de Green retardada.
$$ \bar{h}_{\mu\nu}(t, \vec{x}) = \frac{4G}{c^4} \int \frac{T_{\mu\nu}(t - |\vec{x} - \vec{x}'|/c, \vec{x}')}{|\vec{x} - \vec{x}'|} d^3x' $$
Fazemos uma expansão multipolar, assumindo que a distância ao ponto de observação $r = |\vec{x}|$ é suficientemente maior que o tamanho da fonte ($r \gg |\vec{x}'|$). Usando repetidamente a lei de conservação de energia e momento $\partial^\nu T_{\mu\nu} = 0$, a integral espacial do componente espacial $T_{ij}$ pode ser convertida na derivada temporal do momento da densidade de energia $T_{00}$ (ou seja, densidade de massa $\rho c^2$).

Especificamente, a seguinte identidade é usada:
$$ \int T_{ij} d^3x = \frac{1}{2c^2} \frac{d^2}{dt^2} \int T_{00} x_i x_j d^3x $$
Definindo o tensor momento de quadripolo da distribuição de massa $I_{ij}$ como $I_{ij} = \int \rho(\vec{x}) x_i x_j d^3x$, a amplitude da onda gravitacional $h_{ij}^{TT}$ no gauge TT é finalmente dada pela seguinte "fórmula de quadripolo" (Quadrupole formula):
$$ h_{ij}^{TT}(t, r) = \frac{2G}{c^4 r} \left[ \ddot{I}_{ij}(t - r/c) \right]^{TT} $$
Para gerar ondas gravitacionais, é essencial que a distribuição de massa desvie da simetria esférica (momento de quadripolo) e mude ao longo do tempo. A radiação por monopolos (lei de conservação da massa) ou dipolos (lei de conservação do momento, ou porque a derivada temporal do momento de dipolo seria o momento total que se conserva) é proibida. O coeficiente $\frac{2G}{c^4}$ tem um valor extremamente pequeno de cerca de $1.65 \times 10^{-44} \text{ s}^2/\text{kg m}$, que é a causa fundamental que tornou a detecção de ondas gravitacionais o desafio supremo de um século para a humanidade.

### Ondas Gravitacionais: Realidade Física ou Artefato de Coordenadas? O Debate Histórico e o Argumento das Contas Pegajosas de Feynman

O próprio Einstein abrigou dúvidas sobre a existência de ondas gravitacionais ao longo de sua vida. Embora tenha feito a previsão teórica por conta própria em 1916, em 1936 ele tentou publicar um artigo com Nathan Rosen afirmando que "ondas gravitacionais não existem devido às não-linearidades da relatividade geral" (mais tarde percebendo o erro após o revisor Howard Robertson apontá-lo). Havia um debate feroz entre os físicos da época sobre se "as ondas gravitacionais eram meramente um artefato matemático que aparecia dependendo da escolha do sistema de coordenadas, e não transportavam energia física".

O experimento mental decisivo que pôs fim a esse debate foi o "argumento das contas pegajosas" (Sticky bead argument), apresentado por Richard Feynman na conferência de Chapel Hill em 1957. Imagine contas em uma haste com atrito. Quando uma onda gravitacional passa, o alongamento e encolhimento nas direções ortogonais do espaço-tempo (força de maré no gauge TT) cria uma aceleração relativa entre as contas e a haste. Como há atrito, este movimento gera energia térmica. Já que é gerada energia física, sob forma de calor, a onda gravitacional deve certamente ser uma "realidade física" que carrega energia, um argumento brilhante. Posteriormente, Hermann Bondi e outros provaram matematicamente e rigorosamente que as ondas gravitacionais transportam energia.

---

## Capítulo 2: Cem Anos de Provas Indiretas à Detecção Direta

Mesmo quando a existência de ondas gravitacionais se tornou teoricamente certa, sua detecção direta parecia um sonho. No entanto, observações astronômicas forneceram primeiro a "evidência indireta" de sua existência.

### O Pulsar Binário Hulse-Taylor e o Decaimento Orbital

Em 1974, Russell Hulse e Joseph Taylor usaram o radiotelescópio de Arecibo para descobrir um sistema binário de estrelas de nêutrons, "PSR B1913+16". Este sistema binário orbita o seu centro de gravidade mútuo com um período de cerca de 7,75 horas. Como resultado de muitos anos de observações precisas do tempo de chegada dos pulsos de rádio do pulsar, descobriu-se que o período orbital estava diminuindo cerca de 76 microssegundos por ano (a órbita estava em decaimento).

A taxa de perda de energia (luminosidade) $P$ devida à emissão de ondas gravitacionais pelo sistema binário é expressa usando o quadripolo de massa sem traço $Q_{ij} = I_{ij} - \frac{1}{3}\delta_{ij}I_{kk}$:
$$ P = \frac{G}{5c^5} \left\langle \dddot{Q}_{ij} \dddot{Q}_{ij} \right\rangle $$
Assumindo movimento Kepleriano com uma excentricidade orbital $e$, a taxa de variação $\dot{T}$ do período $T$ pode ser derivada teoricamente. A quantidade observada de decaimento orbital coincidiu perfeitamente com a "perda de energia devido à emissão de ondas gravitacionais" prevista pela teoria da relatividade geral (erro menor que 0,2%). Isso se tornou a primeira evidência indireta indicando a existência de ondas gravitacionais, e Hulse e Taylor receberam o Prêmio Nobel de Física em 1993 por essa conquista.

### O Fantasma do Detector de Barra Ressonante de Joseph Weber

O primeiro esforço sério em direção à detecção direta começou na década de 1960, por Joseph Weber da Universidade de Maryland. Ele utilizou um enorme cilindro de alumínio (Barra de Weber) com 2 metros de comprimento, 1 metro de diâmetro e um peso de cerca de 1,5 toneladas. O princípio era que, se uma onda gravitacional passasse perto da frequência de ressonância do cilindro, a força de maré excitaria vibrações elásticas diminutas no cilindro.

Em 1969, Weber anunciou que "tinha detectado ondas gravitacionais", chocando o mundo da física em todo o planeta. Contudo, embora outros institutos de pesquisa construíssem detectores de barra ressonante semelhantes para replicar os resultados, ninguém conseguiu reproduzir o sinal de Weber. O ruído térmico (movimento Browniano) do alumínio sobrepunha-se ao sinal diminuto das ondas gravitacionais, então com a tecnologia da época, a sensibilidade era absolutamente insuficiente. As alegações de Weber foram finalmente refutadas, mas sua paixão e seus desafios tornaram-se uma base importante que pavimentou o caminho para os detectores interferométricos a laser que se seguiram.


## Capítulo 3: Engenharia Extrema de Interferômetros de Michelson e a Curva do Orçamento de Ruído

Sentindo os limites dos detectores do tipo barra ressonante, os cientistas colocaram os interferômetros de Michelson baseados em laser no centro do palco para a detecção de ondas gravitacionais. Quando uma onda gravitacional passa, o espaço-tempo se estica em uma direção específica e encolhe na direção ortogonal (onda tensorial). O interferômetro capta essa diminuta mudança de fase diferencial $L_x - L_y$. No entanto, para alcançar a sensibilidade de tensão (strain) pretendida de $h \sim 10^{-21} - 10^{-22}$, o "orçamento de ruído" (noise budget) do interferômetro teve de ser suprimido ao seu limite absoluto.

### Os Braços de 4 km do LIGO e as Cavidades de Fabry-Perot

O LIGO (Laser Interferometer Gravitational-Wave Observatory) nos Estados Unidos é um interferômetro em forma de L com 4 km de cada lado, construído em Hanford, Washington, e Livingston, Louisiana. Mas, mesmo com um caminho ótico de 4 km, a contração e expansão esperada do espaço $\Delta L = h \times L$ causada por ondas gravitacionais é de uma grandeza assustadoramente pequena, de $10^{-18}$ metros (menos de 1/1000 do tamanho de um próton).

Para captar essa mudança diminuta, os braços do LIGO incorporam uma "cavidade de Fabry-Perot" (Fabry-Perot cavity). Espelhos semitransparentes (ITM) e espelhos de reflexão total (ETM) são colocados nas duas extremidades dos braços para fazer com que a luz do laser viaje para frente e para trás em média centenas de vezes dentro do braço (finesse $\mathcal{F} \approx 450$). Isso alonga o caminho óptico efetivo para uma escala próxima do comprimento de onda da onda gravitacional, amplificando consideravelmente o deslocamento de fase. Adicionalmente, construiu-se um sistema óptico incrivelmente complexo conhecido como "Interferômetro de Michelson de Fabry-Perot de Reciclagem Dupla", que adiciona um "espelho de reciclagem de potência" (PRM), que empurra a luz que retorna do divisor de feixes para a fonte de luz de volta ao interferômetro, e um "espelho de reciclagem de sinal" (SRM) para otimizar a largura de banda dos componentes do sinal.

### Ruído Quântico: O Dilema entre Shot Noise e Ruído de Pressão de Radiação

O que limita a sensibilidade na faixa de alta frequência (> 200 Hz) do interferômetro é o "shot noise" (ruído de disparo), decorrente da natureza discreta dos fótons. A incerteza de fase devido à flutuação de Poisson do número de fótons que atingem o fotodetector diminui inversamente à raiz quadrada da potência do laser $P$ ($\Delta \phi \propto 1/\sqrt{P}$). Por esta razão, o LIGO usa lasers Nd:YAG estabilizados com dezenas de watts de saída inicial, aumentada para centenas de quilowatts dentro do interferômetro através da reciclagem de energia.

No entanto, à medida que a potência do laser aumenta, o "ruído de pressão de radiação" (Radiation pressure noise) se manifesta na faixa de baixa frequência (< 50 Hz). A flutuação de reação de um grande número de fótons atingindo o espelho faz com que ele balance aleatoriamente. Isso aumenta em proporção à raiz quadrada da potência do laser ($\Delta x \propto \sqrt{P}$).

O ruído de disparo e o ruído de pressão de radiação estão relacionados ao compromisso entre o ruído de medição e a retroação da medição contínua da posição de uma massa livre. A referência determinada por esse compromisso é chamada de Limite Quântico Padrão (Standard Quantum Limit, SQL). Não é um limite absoluto que todo interferômetro seja incapaz de superar: alguns métodos de medição e correlações quânticas podem reduzir o ruído abaixo dessa referência em determinadas faixas de frequência.

### Transcendente ao Limite Quântico Padrão com Luz Espremida (Squeezed Light)

Para superar esse SQL, introduziram-se os "estados de vácuo espremido" (Squeezed vacuum states), o ápice da ótica quântica. É uma técnica para comprimir (espremer) as flutuações, seja da "flutuação de fase" da luz ou da "flutuação de amplitude (pressão de radiação)", aquela que afeta a observação, sacrificando a outra para satisfazer o princípio da incerteza.

O vácuo espremido, gerado por um oscilador paramétrico ótico (OPO) com cristal não linear, é injetado pelo porto escuro do interferômetro. O espremimento dependente da frequência usa uma cavidade de filtro para girar o ângulo de compressão conforme a frequência e melhorar, numa faixa ampla, o compromisso entre o ruído de disparo e o ruído de pressão de radiação. O plano de atualização A+ do LIGO inclui uma cavidade de filtro de 300 m. Uma medição no LIGO Livingston relatou ruído quântico até 3 dB abaixo do SQL entre 35 e 75 Hz. Esse resultado depende do método de medição e da faixa de frequência; não significa que o SQL tenha sido superado em todas as faixas ou em todos os detectores ([plano instrumental A+](https://dcc.ligo.org/public/0197/T2400407/001/Instrument_Science_White_Paper_2025_v1.pdf), [medição do LIGO abaixo do SQL](https://pubmed.ncbi.nlm.nih.gov/39298573/)).

---

## Capítulo 4: Engenharia de Isolamento de Vibração e Flutuações Termodinâmicas de Ruído Térmico e o Teorema de Flutuação-Dissipação

A faixa de baixa a média frequência (10 Hz a 100 Hz) do interferômetro é dominada por perturbações físicas na Terra, a saber, ruídos sísmicos e térmicos. Para alcançar uma precisão de 1/10.000 de um núcleo atômico, ambos devem ser eliminados ao máximo possível.

### Ruído Sísmico e a Função de Transferência de Pêndulos de Múltiplos Estágios

Minúsculas vibrações da superfície da terra (microssismos) possuem uma densidade espectral da ordem de $10^{-7}/f^2 \text{ m}/\sqrt{\text{Hz}}$ dependente da frequência $f$, que é mais de 10 ordens de grandeza maior que os sinais de ondas gravitacionais.

Para bloquear esse ruído sísmico, o isolamento passivo de vibração usando um "pêndulo de múltiplos estágios" (Multiple-stage pendulum) é empregado no LIGO. Um pêndulo de estágio único age como um filtro passa-baixa, que em frequências acima de sua frequência de ressonância $f_0$, atenua a perturbação proporcional a $(f_0/f)^2$. O espelho no final do braço do LIGO (massa de teste) está suspenso por um pêndulo de 4 estágios (suspensão quádrupla). Com isto, a função de transferência na faixa de alta frequência declina agressivamente com a impressionante inclinação de $(f_0/f)^8$.

Além disso, ao combiná-lo com um sistema ativo multi-graus de liberdade de isolamento de vibrações usando sistemas hidráulicos e piezoelétricos (medindo vibrações no chão com um sismógrafo e aplicando forças fora de fase através de controle feedforward e feedback), a vibração do solo em frequências superiores a 10 Hz é praticamente erradicada.

### Ruído Térmico e o Teorema de Flutuação-Dissipação

Mesmo que o isolamento de vibrações seja perfeito, os átomos que compõem o próprio espelho oscilam aleatoriamente devido à energia térmica $k_B T$, contanto que o material não esteja no zero absoluto. Isso é chamado de "ruído térmico" (Thermal noise).

O ruído térmico é descrito pelo teorema de flutuação-dissipação (FDT): a dissipação mecânica de um sistema é acompanhada por flutuações térmicas. Por exemplo, a densidade espectral de potência unilateral do deslocamento de um sistema mecânico linear pode ser expressa usando sua admitância mecânica $Y(f)=v(f)/F(f)$:
$$ S_x(f) = \frac{k_B T}{\pi^2 f^2} \operatorname{Re}[Y(f)] $$
O ruído térmico concreto de um espelho, de seu revestimento ou de sua suspensão depende da geometria, dos materiais, do perfil do feixe e das condições de contorno; portanto, não pode ser generalizado por uma única aproximação $V_0/E$ ([relatório do LIGO sobre FDT e ruído](https://dcc.ligo.org/public/0127/T1600290/010/NikhilMathur_LIGOSURF_PR2.pdf)).

Ao redor de 100 Hz, problemas extremamente severos provêm do "ruído térmico de revestimento" das finas multicamadas dielétricas evaporadas sobre a superfície refletora do espelho, bem como o "ruído térmico de suspensão" originado das fibras de suporte. No LIGO, o ruído térmico da suspensão foi dramaticamente reduzido através da soldagem e penduração do corpo do espelho, feito de sílica fundida de altíssima pureza com perda mecânica mínima, monoliticamente com as fibras de suspensão do mesmo material.

### KAGRA: O Ambiente Subterrâneo da Mina de Kamioka e o Resfriamento Criogênico do Espelho de Safira

A abordagem definitiva para diminuir ainda mais o ruído térmico $S_x(f)$ é baixar a própria temperatura $T$. O caminho escolhido por "KAGRA", o observatório criogênico de ondas gravitacionais japonês de larga escala.

KAGRA é o único no mundo a combinar as seguintes duas inovações tecnológicas:
1. **Baixo Ruído Sísmico num Ambiente Subterrâneo**: Construído a mais de 200 m no subsolo na mina de Kamioka, na província de Gifu. Ele está um ambiente onde o nível basal de ruído sísmico é cerca de 1/100 do da superfície, algo que contribui diretamente a uma melhoria da sensibilidade em baixas frequências.
2. **Espelho de Safira Criogênico**: A "safira monocristalina", com espetacular condutividade térmica a baixas temperaturas, assim como uma perda mecânica minúscula $\phi(f)$, foi adotada como massa de teste. Ela é resfriada até aos 20 K (menos 253 graus) através de criorefrigeradores, juntamente com conexões térmicas extremamente finas de cobre puro (heat links).

O resfriamento criogênico é considerado uma tecnologia absolutamente essencial para a próxima (terceira) geração de telescópios de ondas gravitacionais (como o Einstein Telescope, o Cosmic Explorer). Mesmo enfrentando extremas dificuldades técnicas inerentes a temperaturas criogênicas, como assimetria óptica devido à birrefringência da safira, minúsculas vibrações transmitidas pelo sistema de resfriamento (inclusão de ruído através dos heat links), e a adsorção de gases residuais na superfície do espelho (fenômeno de frosting), o KAGRA desempenha um papel importante como uma máquina de demonstração pioneira para a vanguarda humana.


## Capítulo 5: 14 de Setembro de 2015 – A História por Trás do GW150914 e a Matemática da Análise de Sinais

O momento em que 100 anos de pesquisa teórica e décadas de desafios de engenharia deram frutos chegou de repente. Às 09:50:45 UTC de 14 de setembro de 2015, os detectores do Advanced LIGO em Hanford e Livingston registraram sinais do mesmo evento. O sinal chegou a Livingston 7 milissegundos antes de chegar a Hanford. Após corrigir essa diferença temporal e considerar a orientação distinta dos detectores, as formas de onda concordam bem. Esse foi o GW150914, o primeiro sinal de onda gravitacional detectado diretamente na história humana ([Colaboração Científica LIGO](https://ligo.org/detections/gw150914/)).

### A Colisão de Binário de Buracos Negros e o Defeito de Massa

Como resultado da análise de dados, descobriu-se que este sinal foi emitido quando dois buracos negros com massas 36 e 29 vezes a do Sol se aproximaram num movimento espiral, fundindo-se por fim num único buraco negro massivo de 62 massas solares, num espaço a cerca de 1,3 bilhão de anos-luz (redshift $z \approx 0.09$) da Terra.

O que é notável é o defeito de massa. A soma de 36 + 29 deveria ser 65, mas a massa pós-fusão foi de 62 massas solares. Para onde foi a energia correspondente a essas "3 massas solares" perdidas? De acordo com o $E=mc^2$ de Einstein, toda ela foi convertida em energia pura de ondas gravitacionais e irradiada para o espaço. Por uma mera fração de segundo pouco antes da fusão, o pico de luminosidade das ondas gravitacionais emitidas por este sistema binário atingiu cerca de $3,6 \times 10^{49}$ watts ($\sim 200 \text{ M}_\odot c^2 / \text{s}$), ultrapassando espantosamente a produção total de energia de todas as estrelas do universo observável em mais de 50 vezes.

### O Sinal Chirp: Expansão Pós-Newtoniana e Filtro Casado

A forma de onda de GW150914 era um típico "sinal chirp". Uma forma de onda onde a frequência e a amplitude aumentam rapidamente ao longo do tempo.

A evolução temporal da frequência da onda gravitacional $f$ obedece à seguinte equação diferencial na ordem mais baixa da expansão Pós-Newtoniana (PN) (uma combinação da mecânica Newtoniana e a fórmula do quadripolo):
$$ \dot{f} = \frac{96}{5} \pi^{8/3} \left( \frac{G \mathcal{M}}{c^3} \right)^{5/3} f^{11/3} $$
Aqui, $\mathcal{M}$ é um parâmetro chamado "Chirp mass" (Massa de chirp), e é definido usando as massas dos dois buracos negros $m_1, m_2$ como $\mathcal{M} = \frac{(m_1 m_2)^{3/5}}{(m_1 + m_2)^{1/5}}$. Da mudança observada na frequência da onda gravitacional $\dot{f}$, esta massa de chirp pode ser lida diretamente com extrema precisão (no GW150914, $\mathcal{M} \approx 30 M_\odot$).

Esta forma de onda é amplamente modelada em 3 fases.
1. **Fase Inspiral**: A fase onde os dois buracos negros orbitam e se aproximam. Um modelo de forma de onda usando a aproximação pós-Newtoniana mencionada acima calculada para ordens muito altas (como 3.5PN) é aplicado.
2. **Fase de Fusão (Merger)**: O momento em que os horizontes de eventos se tocam e se fundem violentamente. Como o campo gravitacional é extremamente forte e as não-linearidades dominam, a forma de onda só pode ser prevista pela relatividade numérica usando supercomputadores.
3. **Fase de Ringdown**: A fase onde o buraco negro de Kerr distorcido pós-fusão se assenta em uma forma esférica (tecnicamente oblatada) enquanto irradia energia desnecessária como ondas gravitacionais. É descrita como modos quase-normais (Quasinormal modes) baseados na teoria de perturbação de buracos negros e se torna uma onda senoidal que decai exponencialmente.

O filtro casado (Matched Filtering) permite encontrar um sinal fraco nos dados. A correlação entre os dados observados $s(t)$ e um modelo teórico $h(t)$ é ponderada pelo espectro de ruído do detector $S_n(f)$ e normalizada pela norma do modelo segundo esse espectro. O quadrado da relação sinal-ruído para um deslocamento temporal $t$ é:
$$ \rho^2(t) = \frac{\left|4 \int_0^\infty \frac{\tilde{s}(f)\tilde{h}^*(f)}{S_n(f)}e^{2\pi i f t}\,df\right|^2}{4 \int_0^\infty \frac{|\tilde{h}(f)|^2}{S_n(f)}\,df} $$
Através de computação paralela massiva usando milhões de templates, a SNR de GW150914 foi detectada com uma significância conclusiva de 24.

### Teste de Campo Gravitacional Forte da Relatividade Geral

GW150914 não só provou pela primeira vez a "existência real de buracos negros binários", mas também permitiu pela primeira vez a "verificação da teoria da relatividade geral sob um campo gravitacional extremamente forte e ambiente de alta dinâmica". A forma de onda observada desde o inspiral até o ringdown combinou perfeitamente com as previsões das equações de Einstein. Foi estabelecido um limite superior para a massa do gráviton ($m_g < 1.2 \times 10^{-22} \text{ eV}/c^2$), e foi provado que a velocidade de propagação da gravidade é igual à da luz, impondo restrições extremamente severas às teorias de gravidade alternativas.

---

## Capítulo 6: O Alvorecer da Astronomia Multimensageira e o Futuro da Cosmologia

A detecção de ondas gravitacionais é um marco monumental da física por si só, mas o seu verdadeiro valor reside na colaboração com outros métodos de observação. Luz, ondas de rádio, raios-X, neutrinos e ondas gravitacionais. Começou a era da "astronomia multimensageira", que observa o mesmo fenômeno celeste a partir de múltiplos ângulos usando vários "mensageiros".

### GW170817: Fusão de Estrelas de Nêutrons e Observação Simultânea de Contrapartidas Eletromagnéticas

O maior destaque de tudo isso foi o "GW170817", observado em 17 de agosto de 2017. Isto não era um buraco negro, mas uma onda gravitacional resultante da fusão de duas estrelas de nêutrons. Diferente da fusão de buracos negros, quando estrelas de nêutrons colidem, uma grande quantidade de matéria (matéria rica em nêutrons) é dispersa no espaço, acompanhada de intensa radiação eletromagnética.

Apenas 1,7 segundo após o sinal gravitacional, o monitor de raios gama Fermi da NASA detectou a explosão curta GRB 170817A. A observação conjunta de ondas gravitacionais e raios gama foi a primeira evidência direta de que fusões de estrelas de nêutrons podem produzir explosões curtas de raios gama ([resumo da Colaboração Científica LIGO](https://ligo.org/science-summaries/gw170817grb/)). Além disso, o fato de que as ondas gravitacionais e os raios gama viajaram por 130 milhões de anos-luz e chegaram com apenas 1,7 segundo de diferença mostrou que a velocidade de propagação das ondas gravitacionais $v_{GW}$ e a velocidade da luz $c$ coincidem com altíssima precisão.
$$ -3 \times 10^{-15} < \frac{v_{GW}-c}{c} < +7 \times 10^{-16} $$
Este resultado impôs fortes restrições a teorias de gravidade modificada, incluindo algumas teorias tensor-escalar propostas para explicar a energia escura que preveem uma velocidade de propagação das ondas gravitacionais diferente da velocidade da luz ([estudo LIGO-Virgo sobre GW170817 e GRB 170817A](https://arxiv.org/abs/1710.05834)).

### Kilonova e a Elucidação da Origem de Elementos Pesados (Ouro, Platina)

Algumas horas depois, telescópios ópticos terrestres captaram a luz de uma "kilonova", o resplendor do evento de fusão. É um fenómeno em que os detritos de estrelas de neutrões emitem luz ao sofrerem decaimento radioactivo enquanto se expandem. Observações espectrais detalhadas confirmaram que, durante a fusão, foram sintetizadas grandes quantidades de elementos mais pesados do que o ferro (elementos do processo r).

Até então, a principal origem no universo de elementos pesados como ouro, platina e urânio esteve envolta em mistério (acreditava-se que explosões de supernovas sozinhas não forneciam densidade de nêutrons suficiente para explicar a quantidade). A observação do GW170817 apresentou provas inquestionáveis de que o ouro e a platina que fazem nossos anéis brilharem foram criados muito tempo atrás pela catástrofe cósmica de uma "colisão de estrelas de nêutrons".

### A Inflação do Universo Inicial e Ondas Gravitacionais Primordiais

Um dos alvos finais da astronomia de ondas gravitacionais são as "ondas gravitacionais primordiais" (Primordial Gravitational Waves). Segundo a teoria da inflação, o universo primordial passou por uma breve expansão exponencial. Acredita-se que, durante essa expansão, as flutuações quânticas do espaço puderam ser esticadas até escalas macroscópicas e permanecer como flutuações tensoriais: ondas gravitacionais primordiais.

As ondas gravitacionais primordiais devem deixar marcas no padrão de polarização (polarização modo B) da Radiação Cósmica de Fundo em Micro-ondas (CMB), bem como devem vagar pelo espaço sideral como um Fundo Estocástico de Ondas Gravitacionais direto (Stochastic Gravitational-Wave Background). Se isso puder ser detectado, será a prova direta da teoria da inflação e a chave principal para descobrir as leis da gravidade quântica na região de energias extremas (Grande Teoria Unificada, escala de Planck) da física de partículas.

### Perspectivas para o Telescópio Espacial LISA e Detetores Terrestres da Próxima Geração

Os detetores terrestres atuais (LIGO, Virgo, KAGRA) têm como alvo a faixa de frequências de 10 Hz a vários kHz (buracos negros de massa estelar e fusões de estrelas de nêutrons). No entanto, o universo está repleto de ondas gravitacionais de frequência ainda mais baixa (ciclos lentos). Exemplos incluem as fusões de buracos negros supermassivos de milhões a bilhões de massas solares nos centros de galáxias e as espirais de razão de massa extrema (EMRI) de estrelas compactas.

Para captá-las, estão em curso planos para construir interferómetros gigantes no espaço, longe das limitações do ruído sísmico terrestre. É o projeto LISA (Laser Interferometer Space Antenna), liderado principalmente pela Agência Espacial Europeia (ESA). LISA será um interferómetro espacial com três naves em formação triangular equilátera, separadas por 2,5 milhões de quilómetros, a orbitar o Sol e ligadas por feixes laser (lançamento previsto para 2035, [informações da missão LISA da ESA](https://www.esa.int/missions/about-us/directorates/science/lisa/lisa)). A banda de frequências irá de $10^{-4}$ Hz a $10^{-1}$ Hz, permitindo estudar fusões de buracos negros supermassivos e investigar a formação e evolução das galáxias.

Ao mesmo tempo, estão em desenvolvimento conceitos para detetores terrestres de terceira geração com braços de 10 a 40 km (o Einstein Telescope na Europa e o Cosmic Explorer nos EUA). Se forem construídos, poderão ampliar o alcance das observações de fusões distantes e talvez detetar alguns sistemas binários de buracos negros com redshifts superiores a $z=10$ ([sensibilidade astrofísica do Cosmic Explorer](https://cosmicexplorer.org/sensitivity.html)).

---

## Conclusão: O Legado de Einstein e o Além

A detecção direta de ondas gravitacionais foi uma proeza extraordinária, realizada exatamente no 100º aniversário de sua previsão teórica. É um ponto de virada histórico no qual a humanidade tornou-se capaz não só de "ver", mas de "ouvir" o universo.

Os interferómetros laser combatem as minúsculas flutuações do ruído quântico e térmico, isolam as vibrações da Terra e captam as distorções extremas do espaço-tempo. Por trás deles estão a dedicação e o engenho de milhares de cientistas e engenheiros ao longo de várias gerações. A concordância entre as previsões da fórmula do quadripolo e da expansão pós-newtoniana e os sinais reais do universo mostra a profundidade da física e a capacidade da inteligência humana.

Estamos apenas no início da astronomia das ondas gravitacionais. O desenvolvimento da rede internacional de observação do LIGO, Virgo e KAGRA, a construção de detetores terrestres de nova geração e o lançamento de interferómetros espaciais como o LISA farão avançar este campo. A sinfonia multimensageira de ondas gravitacionais, ondas electromagnéticas e neutrinos continuará a revelar-nos novos aspetos do universo. Depois de resolver a última tarefa deixada por Einstein, a humanidade avança agora para novas questões cosmológicas que nem ele poderia ter imaginado.
