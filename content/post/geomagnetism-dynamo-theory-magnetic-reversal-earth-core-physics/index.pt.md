---
title: "Por que a Terra é um íman gigante?: Geomagnetismo, inversões e teoria do dínamo"
slug: "geomagnetism-dynamo-theory-magnetic-reversal-earth-core-physics"
date: 2026-10-14T01:00:00+09:00
image: "eyecatch.jpg"
description: "A orientação estável de uma bússola em direção ao norte encerra um dos maiores mistérios da física planetária: como pode a Terra manter um campo magnético global se o seu interior atinge temperaturas milhares de graus acima do ponto de Curie de qualquer íman permanente? Da obra De Magnete de William Gilbert à magnetohidrodinâmica (MHD), ao ciclo alfa-ómega, às inversões magnéticas do Chibaniano e ao escudo da magnetosfera que protege a vida do vento solar."
categories:
  - "Ciências Naturais"
  - "Geofísica e Ciências Planetárias"
  - "Eletromagnetismo e Dinâmica de Fluidos"
tags:
  - "Geomagnetismo"
  - "Teoria do Dínamo"
  - "Magnetohidrodinâmica"
  - "Inversão Magnética"
  - "Núcleo Externo"
  - "Chibaniano"
  - "Magnetosfera"
math: true
draft: false
---

Coloque uma bússola na palma da sua mão e verá a agulha estabilizar-se com precisão rumo ao norte. Esta propriedade orientou expedições marítimas através dos séculos e hoje calibra os dispositivos digitais. Consideramos natural que <strong>a Terra seja um íman colossal</strong>.

Contudo, este facto encerra um enigma físico de primeira grandeza: <strong>como pode o interior da Terra sustentar um campo magnético?</strong>

Os manuais escolares por vezes representam um enorme íman de barra no interior da Terra. Na realidade, a temperatura aumenta com a profundidade e estima-se que, perto do centro, seja de cerca de <strong>5.000–6.000 °C (aproximadamente 5.300–6.300 K)</strong>, comparável à da superfície do Sol. ([NASA](https://science.nasa.gov/svs/a-guide-to-cosmic-temperatures/))

Na física da matéria condensada, todos os materiais ferromagnéticos perdem a sua magnetização espontânea ao atingir a <strong>temperatura de Curie ($T_C$)</strong>, que no ferro é de apenas <strong>770 °C</strong>. Acima deste patamar, a agitação térmica aniquila a ordem dos spins atómicos, tornando o metal paramagnético.

O campo principal é gerado pelo geodínamo no núcleo externo líquido e condutor. As rochas magnetizadas da litosfera também produzem anomalias locais; a profundidade até à qual conservam a magnetização varia conforme o fluxo térmico e os minerais presentes.

Como consegue o planeta gerar o seu campo magnético e por que razão os polos <strong>se inverteram centenas de vezes</strong> na história geológica?

```mermaid
flowchart TD
    subgraph GEODYNAMO_PT ["Fundamentos Físicos do Geodínamo Terrestre"]
        direction TB
        HEAT["Fontes de Energia Térmica do Núcleo\n- Calor primordial de acreção\n- Calor latente de cristalização do núcleo interno\n- Flutuabilidade química pela ejeção de elementos leves"]
        
        OUTER_CORE["Núcleo Externo Líquido\n- Profundidade: 2.900 a 5.150 km\n- Liga metálica ferro-níquel fundida\n- Alta condutividade elétrica σ ~ 10^6 S/m\n- Viscosidade incrivelmente semelhante à da água!"]
        
        ROTATION["Rotação Planetária e Força de Coriolis\n- Organiza a convecção em colunas de vórtice de Taylor\n- Confere helicidade ao fluido condutor"]
        
        MHD_ENGINE["Circuito do Dínamo Magnetohidrodinâmico (MHD)\n- Equação de indução: ∂B/∂t = ∇ × (u × B) + η ∇^2 B\n- Efeito ω: Rotação diferencial estica o campo em anéis toroidais\n- Efeito α: Vórtices helicoidais regeneram o dipolo norte-sul"]
        
        SHIELD["Escudo Protetor: A Magnetosfera\n- Deflexão do plasma do vento solar pela força de Lorentz\n- Cinturas de radiação de Van Allen e auroras polares"]

        HEAT --> OUTER_CORE
        OUTER_CORE --> ROTATION
        ROTATION --> MHD_ENGINE
        MHD_ENGINE --> SHIELD
    end
```

---

## 1. O fim do íman permanente: Gilbert e o limite de Curie

Em 1600, <strong>William Gilbert</strong> publicou *De Magnete*, e usou uma esfera de magnetite (*terrella*) para apoiar a ideia de que a própria Terra atua como um grande íman.

Em 1895, <strong>Pierre Curie</strong> mostrou que o ferro perde a magnetização espontânea acima de 770 °C. O campo principal é gerado pelo movimento do metal condutor no núcleo externo; as rochas magnetizadas da crosta também contribuem para anomalias locais.

---

## 2. O núcleo externo: Um oceano metálico fluido como a água

A sismologia revelou a estrutura interna da Terra:
- <strong>Núcleo interno sólido</strong> (5.150 a 6.371 km): Esfera metálica cristalizada sob pressões descomunais;
- <strong>Núcleo externo líquido</strong> (2.900 a 5.150 km): Camada fundida de 2.260 km de espessura.

Sob milhões de atmosferas de pressão, o ferro líquido possui uma viscosidade de $10^{-6} \, \text{m}^2/\text{s}$, <strong>idêntica à da água potável</strong>. O núcleo externo é um tempestuoso mar metálico condutor em contínua agitação.


A comparação com a água é aproximada: $10^{-6}\,\mathrm{m^2/s}$ é uma estimativa da viscosidade cinemática molecular, não uma medição direta no núcleo. O transporte efetivo da turbulência pode ser diferente.
---

## 3. Magnetohidrodinâmica e o dínamo autoexcitado

O movimento do fluido condutor cria o <strong>geodínamo</strong>, expresso pela <strong>equação de indução magnética</strong>:

$$\frac{\partial \mathbf{B}}{\partial t} = \nabla \times (\mathbf{u} \times \mathbf{B}) + \eta \nabla^2 \mathbf{B}$$

onde $\eta = \frac{1}{\mu_0 \sigma}$ é a difusividade magnética.

Se a convecção parasse, o campo magnético extinguir-se-ia por calor de Joule em <strong>20.000 anos</strong>. Com um número de Reynolds magnético $R_m \sim 100 \text{ a } 1000 \gg 1$, o <strong>teorema das linhas congeladas de Alfvén</strong> garante que as linhas de força viajam arrastadas pelo fluido, sendo constantemente esticadas e revigoradas.


Os cerca de 20.000 anos são uma estimativa do tempo de decaimento livre para determinados valores de condutividade e escala terrestre. A amplificação indutiva depende do escoamento e das condições de contorno; o movimento, por si só, não garante um dínamo autossustentado.
---

## 4. O ciclo $\alpha$-$\omega$: A rotação planetária como gerador

O teorema de Cowling dita que um fluxo perfeitamente axissimétrico não consegue sustentar um dínamo. A rotação da Terra força um escoamento helicoidal tridimensional:

```mermaid
flowchart LR
    subgraph DYNAMO_PT ["Ciclo de Retroalimentação Dínamo α-ω"]
        direction TB
        POL_PT["Campo Poloidal Dipolar (Norte-Sul)"] -->|Rotação Diferencial| TOR_PT["Efeito ω: Deformação azimutal gerando campo toroidal interno (Leste-Oeste)"]
        TOR_PT -->|Convecção Térmica + Força de Coriolis| HELIX_PT["Colunas Helicoidais de Taylor"]
        HELIX_PT -->|Efeito α: Torção e regeneração do dipolo| POL_PT
    end
```

1. <strong>Efeito $\omega$:</strong> A rotação diferencial estica as linhas de campo norte-sul ao longo do equador, formando um gigantesco <strong>campo toroidal</strong> interno de centenas de gauss.
2. <strong>Efeito $\alpha$:</strong> O calor ascensional sofre a <strong>força de Coriolis</strong>, formando vórtices helicoidais em saca-rolhas (<strong>colunas de Taylor</strong>). Estes redemoinhos torcem o campo toroidal em laços verticais, restaurando o <strong>campo dipolar poloidal</strong>.


O ciclo α–ω é um esquema conceptual da teoria de campo médio. O escoamento e o campo reais do núcleo são tridimensionais e mais complexos; a força de Coriolis não roda simplesmente cada linha de campo num ângulo fixo de 90°. Vários mecanismos de dínamo continuam a ser estudados.
---

## 5. Memória das rochas: Inversões magnéticas e o Chibaniano

Ao arrefecer abaixo do ponto de Curie, os minerais magnéticos da lava registam a orientação do campo magnético da Terra (<strong>magnetização termorremanescente</strong>).

Em 1906, Bernard Brunhes descreveu lavas francesas cuja magnetização tinha sentido oposto ao campo atual. Em 1929, o geofísico japonês <strong>Motonori Matsuyama</strong> estudou rochas vulcânicas mais antigas e concluiu que o campo terrestre tivera polaridade inversa no início do Quaternário. Isso não demonstra que as inversões ocorram em ciclos regulares. O intervalo entre há 774.000 e 2,58 milhões de anos é denominado <strong>Época de Matsuyama</strong>. O padrão de anomalias magnéticas nos fundos marinhos confirmou a tectónica de placas.

Em 2020, a IUGS ratificou o <strong>Chibaniano (Chibanian)</strong>: uma secção geológica em Chiba (Japão) que regista com admirável nitidez a última inversão completa (limite Matuyama-Brunhes há 774.000 anos).

---

## 6. O caos das simulações computacionais

Em 1995, Glatzmaier e Roberts publicaram uma simulação tridimensional e autoconsistente do geodínamo, na qual o campo magnético se manteve por mais de 40.000 anos e acabou por inverter-se. O modelo mostra que uma inversão pode ocorrer sem um gatilho externo; não prova que as inversões sejam inevitáveis nem que todas sigam o mesmo mecanismo.

---

## 7. O escudo vital da magnetosfera

O campo magnético terrestre altera a interação do vento solar com a alta atmosfera e forma a <strong>magnetosfera</strong>. Para uma partícula de carga $q$ e velocidade $\mathbf{v}$, a força de Lorentz é $\mathbf{F}=q(\mathbf{E}+\mathbf{v}\times\mathbf{B})$. Algumas partículas ficam presas nas <strong>cinturas de radiação de Van Allen</strong>; as que chegam às regiões polares contribuem para as <strong>auroras</strong>. A posição da magnetopausa varia conforme as condições do vento solar.

<strong>Marte</strong> não possui um campo magnético intrínseco global como o da Terra. As observações da missão MAVEN indicam que o vento e a radiação solares contribuem para a perda de gases atmosféricos, mas a evolução da atmosfera tem várias causas. Não há base para afirmar que o vento solar tenha removido diretamente os oceanos marcianos; parte da água pode permanecer congelada ou no subsolo.

O turbilhão de ferro incandescente nas entranhas da Terra é o protetor invisível que preserva a vida no nosso planeta.


---

## 8. Comparação entre planetas e luas

A comparação mostra que um dínamo não depende de uma única condição. Mercúrio possui um campo global fraco. Marte não tem hoje um campo global, mas partes da sua crosta preservam a magnetização de um campo antigo. Júpiter possui um campo próprio intenso, e Ganímedes é a única lua conhecida com campo magnético próprio.

Vénus também não tem atualmente um campo global próprio como o da Terra. A rotação lenta, por si só, não explica essa ausência. Existem hipóteses relacionadas com o crescimento do núcleo interno, o fluxo de calor através do manto e a história de formação do planeta; a questão continua em aberto.

## 9. Mudanças atuais e Anomalia do Atlântico Sul

Desde o início das medições na década de 1830, a intensidade média do campo à superfície da Terra diminuiu cerca de 10%. O campo pode variar sem inversão, pelo que esta diminuição não prova que uma inversão esteja iminente. Os intervalos entre inversões são irregulares.

A Anomalia do Atlântico Sul (SAA) é uma região de campo mais fraco sobre partes da América do Sul e do Atlântico Sul. Os satélites que a atravessam podem enfrentar maior risco de radiação para os instrumentos, mas as mudanças da SAA não provam que uma inversão tenha começado. As observações da NASA mostram que a sua forma muda e que surgem duas regiões mais fracas.

Segundo o registo geológico, uma inversão costuma durar centenas a milhares de anos. O campo atual, por si só, não permite prever quando ocorrerá a próxima. O campo magnético é uma parte da interação da Terra com o ambiente espacial, mas não é o único fator que afeta a atmosfera ou a vida.

Fontes: [USGS](https://www.usgs.gov/faqs/are-we-about-have-a-magnetic-reversal) · [NASA: Anomalia do Atlântico Sul](https://science.nasa.gov/svs/south-atlantic-anomaly-2015-through-2025/) · [NASA: estudo de Vénus](https://science.nasa.gov/wp-content/uploads/2023/11/venus-flagship-mission.pdf)

## Conclusão: o campo magnético terrestre em mudança

O campo que orienta uma bússola não é um íman permanente e imutável. É gerado pelo movimento de fluido condutor no núcleo externo líquido e muda ao longo do tempo. A magnetização preservada nas rochas regista parte dessa história.

O geomagnetismo liga o interior de um planeta ao seu ambiente espacial. Para o compreender, é preciso combinar observações, registos geológicos e modelos físicos, distinguindo as evidências estabelecidas das questões ainda em aberto.
