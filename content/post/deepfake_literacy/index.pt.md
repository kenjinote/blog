---
title: 'Deepfakes e literacia da informação: métodos de deteção e limites'
slug: 'deepfake-info-literacy'
date: "2026-09-12T12:00:00+09:00"
image: 'img/eyecatch.jpg'
math: true
mermaid: true
categories: ["security", "ai", "society"]
tags: ["Deepfake", "GAN", "C2PA", "Information Literacy"]
description: 'Introdução aos media sintéticos, à investigação sobre deteção por frequência e rPPG, aos limites da perícia digital e ao papel da proveniência C2PA.'
---

# Introdução: A Era em que as Fronteiras entre a Realidade e a Ficção se Dissolvem

A IA generativa é hoje amplamente utilizada para criar e editar texto, áudio, imagens e vídeo. Estas tecnologias apoiam a criação, mas o seu uso abusivo também acarreta riscos, como media sintéticos que imitam uma pessoa ou são confundidos com acontecimentos reais. Este artigo aborda a tecnologia por detrás dos deepfakes, incluindo media sintéticos e manipulados, e os métodos de deteção e os seus limites.

Entre os exemplos de uso abusivo estão discursos que imitam alguém, fraudes em nome de dirigentes empresariais e imagens ou vídeos sexuais não consentidos. Os efeitos, como a disseminação de informação falsa, variam consoante o caso e o contexto; não se deve presumir que os media sintéticos, por si só, causaram um resultado político ou social específico.

Uma imagem ou vídeo com aspeto realista não comprova a sua origem nem a veracidade das afirmações que contém. Este artigo apresenta como se criam media sintéticos, métodos de perícia digital em investigação e os seus limites, bem como o papel de informações de proveniência como a C2PA, com exemplos de fórmulas e código. O resultado de um detetor também não permite, por si só, determinar se um conteúdo é autêntico.

---

# 1. Os Mecanismos da IA Generativa que Sustentam os Deepfakes

Para compreender os deepfakes, precisamos primeiro de perceber como funcionam as IAs generativas fundamentais. Atualmente, as duas principais arquiteturas utilizadas na geração de imagens e vídeos de alta definição são as Redes Adversárias Generativas (GAN - Generative Adversarial Networks) e os Modelos de Difusão (Diffusion Models).

## 1.1 Redes Adversárias Generativas (GAN)

Propostas por Ian Goodfellow e os seus colegas em 2014, as GANs serviram como faísca para a tecnologia dos deepfakes. Numa GAN, duas redes neuronais assumem o papel de um "falsificador" e de um "polícia", competindo entre si (aprendizagem adversária) para gerar dados altamente realistas.

- **Gerador (Generator, $G$)**: Recebe um ruído aleatório (variável latente $z$) como entrada e produz dados muito semelhantes aos reais (como uma imagem).
- **Discriminador (Discriminator, $D$)**: Determina se os dados de entrada são "Reais (Real)", provenientes de um conjunto de dados autêntico, ou "Falsos (Fake)", criados pelo gerador.

Estas duas redes progridem no seu treino otimizando uma função de perda formulada como o seguinte jogo Minimax:

$$
\min_G \max_D V(D, G) = \mathbb{E}_{x \sim p_{data}(x)}[\log D(x)] + \mathbb{E}_{z \sim p_{z}(z)}[\log(1 - D(G(z)))]
$$

Aqui, $x$ representa dados reais e $z$ é uma variável latente (ruído). O discriminador $D$ maximiza a função objetivo, enquanto o gerador $G$ tenta minimizá-la para enganar o discriminador. A equação descreve o objetivo de treino; não garante a convergência para um equilíbrio de Nash nem que os resultados gerados sejam indistinguíveis dos dados reais.

```mermaid
flowchart LR
    Z["Vetor Latente (Latent Vector Z)"] --> G["Gerador (Generator)"]
    G --> F["Imagem Falsa (Fake Image)"]
    R["Imagem Real (Real Image)"] --> D["Discriminador (Discriminator)"]
    F --> D
    D --> O["Classificação (Real/Fake)"]
    O -.->|"Loss Feedback"| G
    O -.->|"Loss Feedback"| D
```

## 1.2 Modelos de Difusão (Diffusion Models)

Nos últimos anos, os modelos de difusão têm sido amplamente usados na geração de imagens e são adotados por sistemas como Midjourney e Stable Diffusion. O desempenho varia consoante o modelo e a aplicação. Estes modelos combinam um processo direto, que adiciona gradualmente ruído aos dados, e um processo reverso, que gera dados a partir do ruído.

No **processo de difusão direto (Forward Process)**, ruído Gaussiano é gradualmente adicionado a uma imagem limpa $x_0$ a cada passo de tempo $t$. Este processo é representado como uma cadeia de Markov através da seguinte fórmula:


Para conhecer melhor estes conceitos, consulte [ruído gaussiano](https://kenji.blog/pt/p/gauss/), [cadeia de Markov](https://kenji.blog/pt/p/markov-chain/).

$$
q(x_t | x_{t-1}) = \mathcal{N}(x_t; \sqrt{1 - \beta_t} x_{t-1}, \beta_t \mathbf{I})
$$

Aqui, $\beta_t$ é um parâmetro de agendamento que controla a variância do ruído. Após passos suficientes $T$, a imagem $x_T$ transforma-se em ruído aleatório completo.

No **processo de difusão reverso (Reverse Process)**, uma rede neuronal (geralmente com uma arquitetura U-Net) aprende a prever o ruído a partir da imagem ruidosa $x_t$ para restaurar o passo anterior $x_{t-1}$. Ao combinar este processo com condicionamento (como um prompt de texto), é possível gerar imagens a partir de ruído de acordo com as condições fornecidas.

---

# 2. Perícia Digital: Explorando as Marcas das Criações Generativas

A investigação sobre a deteção de media sintéticos e manipulados analisa indícios como estatísticas de píxeis, componentes de frequência, consistência temporal e sincronização entre áudio e vídeo. Não existe um artefacto único que tenha obrigatoriamente de aparecer em todo o conteúdo gerado. O desempenho depende do gerador, dos dados de treino, da compressão, da edição e de outras condições; pode diminuir perante métodos desconhecidos ou media do mundo real. O NIST aponta a generalização para geradores desconhecidos e a robustez ao pós-processamento como desafios.

## 2.1 Análise no Domínio da Frequência e DCT (Transformada Discreta de Cosseno)

A análise de frequência é uma das famílias de métodos estudadas para detetar imagens geradas ou manipuladas. Alguns métodos de geração ou etapas de processamento podem produzir padrões de frequência, mas estes variam consoante o modelo e o processamento posterior, e não são comuns a todos os GAN ou modelos de difusão. As imagens naturais também contêm componentes de alta frequência.

O método mais utilizado para detetar isto é a **Transformada Discreta de Cosseno (Discrete Cosine Transform, DCT)**. A DCT expressa uma imagem como a soma de ondas de cosseno com diferentes frequências. A equação para a DCT bidimensional é a seguinte:

(Os fatores de normalização foram omitidos.)

$$
X_{k_1, k_2} = \sum_{n_1=0}^{N_1-1} \sum_{n_2=0}^{N_2-1} x_{n_1, n_2} \cos\left[\frac{\pi}{N_1}\left(n_1 + \frac{1}{2}\right)k_1\right] \cos\left[\frac{\pi}{N_2}\left(n_2 + \frac{1}{2}\right)k_2\right]
$$

Em alguns conjuntos de dados, as estatísticas de frequência diferem entre imagens geradas e naturais, mas o padrão depende dos dados e pode mudar com a compressão ou o redimensionamento. O código Python seguinte calcula a soma dos valores absolutos dos coeficientes de alta frequência (uma característica L1). Não é um detetor, e os valores de imagens com tamanhos ou pré-processamentos diferentes não podem ser comparados diretamente.

```python
import cv2
import numpy as np
import scipy.fftpack

def extract_high_frequency_features(image_path):
    # Carregar a imagem e convertê-la para tons de cinza
    img = cv2.imread(image_path, cv2.IMREAD_GRAYSCALE)
    if img is None:
        raise ValueError("Image not found")
    
    # Aplicar a Transformada Discreta de Cosseno (DCT) 2D
    # Primeiro aplica-se a DCT 1D nas linhas e, em seguida, a DCT 1D nas colunas
    dct_result = scipy.fftpack.dct(scipy.fftpack.dct(img.T, norm='ortho').T, norm='ortho')
    
    # Extrair os componentes de alta frequência (mascarando a região de baixa frequência superior esquerda como zero)
    rows, cols = dct_result.shape
    mask = np.ones((rows, cols))
    
    # Mascarar 10% das linhas e das colunas no canto superior esquerdo (cerca de 1% da área)
    mask[:int(rows*0.1), :int(cols*0.1)] = 0
    
    high_freq_features = dct_result * mask
    
    # Somar os valores absolutos dos coeficientes de alta frequência (característica L1)
    high_freq_l1 = np.sum(np.abs(high_freq_features))
    
    return high_freq_l1


```

As características de frequência são indícios possíveis a avaliar em conjunto com outras provas. Isto não significa que todos os geradores falhem ao reproduzir um padrão específico, nem que um valor simples permita identificar imagens geradas.

---

# 3. Sinais biológicos em vídeo: potencial e limites do rPPG

Na investigação sobre deteção de vídeo, a fotopletismografia remota (rPPG), que estima um sinal de pulso a partir de alterações de cor em zonas do rosto, tem sido estudada como possível indício complementar.

As alterações do volume sanguíneo a cada batimento cardíaco provocam pequenas variações na luz refletida pela pele. O rPPG é uma área de investigação que estima este sinal a partir de vídeo de uma câmara, sem contacto. A iluminação, os movimentos da cabeça, as características da câmara, a compressão e o tom de pele podem afetar a estimativa; por isso, um único canal de cor nem sempre fornece um sinal de pulso estável.

O modelo fundamental da rPPG com base na absorção e reflexão da luz é expresso pela lei de Beer-Lambert da seguinte forma:

$$
I(t) = I_0(t) e^{-\left( \mu_{dc} + \mu_{ac}(t) \right) d}
$$

Aqui, $I(t)$ é a intensidade da luz captada pela câmara, $I_0(t)$ é a intensidade da fonte de luz, $\mu_{dc}$ é o coeficiente estático de absorção de luz dos tecidos, $\mu_{ac}(t)$ é o coeficiente dinâmico de absorção de luz resultante do fluxo sanguíneo (batimento cardíaco), e $d$ é a distância do trajeto da luz.

Um sinal de pulso facial não é necessariamente preservado como sinal biológico consistente num vídeo; os resultados variam consoante o método de manipulação e as condições do vídeo. Um sinal rPPG fraco, por si só, não comprova que um vídeo é falso. A investigação também demonstrou ataques que perturbam a estimativa do pulso através de alterações digitais periódicas no vídeo ou de iluminação periódica; por isso, as avaliações devem considerar iluminação, movimento, compressão e outras condições.

```mermaid
flowchart LR
    V["Vídeo de Entrada (Video Stream)"] --> F["Deteção e Rastreamento Facial (Face Tracking)"]
    F --> R["Extração da Região de Interesse (ROI Extraction)"]
    R --> S["Pooling Espacial (Spatial Pooling)"]
    S --> B["Filtro Passa-Banda (Bandpass Filter)"]
    B --> H["Extração do Sinal Cardíaco (Heartbeat Signal)"]
    H --> A["Avaliação complementar com outras provas"]
```

O exemplo seguinte cria uma série temporal simples de cor a partir de vídeo. Omite o seguimento da região facial, a correção da iluminação e a leitura da taxa real de fotogramas da câmara; não é adequado para uso médico nem para classificar media como autênticos ou falsos.

```python
import cv2
import numpy as np
from scipy import signal

def extract_rppg_signal(video_path):
    cap = cv2.VideoCapture(video_path)
    green_signals = []
    
    while cap.isOpened():
        ret, frame = cap.read()
        if not ret:
            break
            
        # 1. Deteção facial e extração da ROI (Região de Interesse, ex: testa ou bochechas)
        # roi = detect_face_and_extract_roi(frame)
        # Aqui, para simplificar, a parte central do frame será usada como ROI
        h, w = frame.shape[:2]
        roi = frame[int(h*0.3):int(h*0.6), int(w*0.4):int(w*0.6)]
        
# O OpenCV usa BGR por predefinição; o índice 1 seleciona o canal verde
# Alguns métodos rPPG usam o canal verde; a qualidade do sinal depende das condições de gravação
        g_channel = roi[:, :, 1]
        
        # 3. Pooling espacial (cálculo do valor médio)
        mean_g = np.mean(g_channel)
        green_signals.append(mean_g)
        
    cap.release()
    
    if len(green_signals) == 0:
        return None
        
    # 4. Remoção de ruído usando um filtro passa-banda
    # Extrair a faixa de frequência da frequência cardíaca humana (ex: 0.7Hz a 2.5Hz = 42 a 150 bpm)
    fps = 30.0 # Framerate provisório
    nyquist = 0.5 * fps
    low = 0.7 / nyquist
    high = 2.5 / nyquist
    b, a = signal.butter(3, [low, high], btype='bandpass')
    filtered_signal = signal.filtfilt(b, a, green_signals)
    
    return filtered_signal

# Não utilize esta série temporal isoladamente para avaliar a saúde ou decidir se um vídeo é falso.
# As avaliações de investigação usam vários sinais e condições, incluindo dados desconhecidos e taxas de falsos positivos.
```

---

# 4. O Infinito "Jogo do Gato e do Rato": Aprendizagem Adversária e Técnicas de Evasão

A análise de frequência e o rPPG são métodos forenses em estudo, mas não são detetores universais. O desempenho pode mudar com o método de geração e os indícios podem enfraquecer devido a operações correntes, como compressão e edição. A avaliação deve incluir geradores desconhecidos e condições do mundo real.

Há investigação sobre ataques que enfraquecem as características usadas por certos detetores ou acrescentam outros sinais. Não existe, porém, um procedimento geral em que integrar qualquer detetor como discriminador de uma GAN permita contornar a deteção; os resultados dependem do modelo, dos dados e do método visado.

Speth et al. (2022) relataram experiências em condições específicas que perturbam a estimativa rPPG através de alterações digitais periódicas no vídeo ou de iluminação periódica. Esse resultado demonstra uma possibilidade de ataque nessas condições; não significa que todos os métodos rPPG sejam igualmente vulneráveis.

Os resultados da deteção dependem dos media e das condições de avaliação. A deteção passiva pode fornecer indícios úteis, mas uma pontuação isolada não deve ser tratada como prova conclusiva; deve ser combinada com verificações de proveniência e outras provas independentes.

---

# 5. Contramedidas Fundamentais: Prova de Proveniência e a Estrutura C2PA

Como abordagem distinta da deteção passiva, a C2PA (Coalition for Content Provenance and Authenticity) é uma especificação aberta para registar e verificar informações assinadas sobre a proveniência e o histórico de edição de conteúdos. Esses dados, por si só, não determinam se o conteúdo ou as afirmações são verdadeiros.

A especificação C2PA reúne declarações (assertions) sobre a origem ou as alterações de um ativo num manifesto, associado ao conteúdo através de hashes e assinaturas digitais. Os dados dependem das declarações fornecidas pela implementação e por quem os regista; não incluem necessariamente a identidade real do criador nem um histórico completo. A assinatura ajuda a verificar a integridade do registo e a sua associação ao ativo, mas não garante que as declarações sejam verdadeiras.

## 5.1 O Mecanismo da C2PA

Para contexto, consulte esta introdução à [criptografia de chave pública e às assinaturas digitais](https://kenji.blog/pt/p/modern-cryptography-public-key-hash-signature/).

As tecnologias principais da C2PA são a assinatura digital por via de Infraestrutura de Chave Pública (PKI) e a vinculação através de hash criptográfico dos conteúdos.

1. **Geração do manifesto**: Uma câmara ou software compatível regista no manifesto as declarações fornecidas sobre a origem e as alterações. Os campos variam conforme a ferramenta e o fluxo de trabalho.
2. **Assinatura criptográfica**: os hashes e uma [assinatura digital](https://kenji.blog/pt/p/modern-cryptography-public-key-hash-signature/) permitem que uma ferramenta de verificação confirme a associação entre o manifesto e o ativo.
3. **Armazenamento e referência**: O manifesto é normalmente incorporado no ativo, embora alguns formatos e serviços o possam guardar ou referenciar separadamente. Os metadados também podem ser removidos.

Uma ferramenta compatível pode verificar a associação criptográfica entre o manifesto disponível e o ativo, bem como detetar alterações ao registo assinado. A informação C2PA é opcional e pode ser removida ou não ser atualizada por ferramentas incompatíveis. Uma validação bem-sucedida não comprova que as declarações do manifesto sejam verdadeiras.

```mermaid
flowchart TD
    C["Criador / Câmara (Creator/Camera)"] --> M["Geração de Metadados (Manifest Generation)"]
    M --> S["Assinatura e Vinculação (Cryptographic Signature)"]
    S --> A["Ativo com Manifesto C2PA (Asset with C2PA Manifest)"]
    A --> P["Plataforma (Social Media Platform)"]
    P --> V["Processo de Verificação (Validation Process)"]
    V --> U["Exibição para o Utilizador (Content Credentials UI)"]
```

## 5.2 Consultar Content Credentials

Em aplicações ou ferramentas de verificação compatíveis com C2PA, podem ser apresentados o estado da assinatura e os dados de proveniência registados. A apresentação varia conforme o serviço; não existe um selo comum a todas as redes sociais ou imagens. A ausência de Content Credentials também não prova que uma imagem seja falsa.

A C2PA não certifica automaticamente o que é "autêntico". Fornece informação que pode apoiar a avaliação da assinatura, de quem registou os dados e da sua fonte, em conjunto com outras provas. A proveniência não determina o que uma imagem ou vídeo representa, se uma descrição é exata ou se as circunstâncias alegadas são verdadeiras. Metadados podem estar ausentes; alguns sistemas podem permitir recuperar referências através de credenciais duráveis.

---

# 6. Literacia da Informação de Próxima Geração: O Que Podemos Fazer

As medidas técnicas (como os detetores de deepfakes ou a prova de proveniência através da C2PA) são meras infraestruturas para proteger a sociedade. Em última análise, quem decide se consome e difunde a informação é o nosso cérebro humano.

A "literacia da informação" de próxima geração na era da IA significa adotar a seguinte postura:

1. **Evitar a difusão por impulso (Stop and Think)**
   Perante imagens chocantes ou conteúdos que incitam à raiva, faça uma pausa antes de republicar ou partilhar. A motivação e o efeito variam conforme o caso; confirme o contexto e a fonte.
2. **Confirmar a "fonte" da informação (Verify the Source)**
   A informação provém de uma fonte fiável? Se houver dados de proveniência, verifique quem os registou e se a assinatura é válida; compare também com outras fontes independentes. A ausência desses dados não determina a veracidade.
3. **Manter um ceticismo saudável (Healthy Skepticism)**
   Não é preciso ser pessimista nem assumir que tudo é falso. Áudio, vídeo e texto podem ser editados ou sintetizados; avalie cada afirmação com base nas provas e na proveniência disponíveis.

# Conclusão

A evolução da IA tornou mais acessível a criação de conteúdos sintéticos, enquanto os métodos de deteção e verificação continuam a ser estudados.

A investigação em análise de frequência e rPPG estuda indícios em condições específicas, enquanto a C2PA fornece informações para verificar a proveniência dos media. Nenhum destes métodos garante a verdade por si só. É importante combinar informações de origem, registos, cobertura independente e fontes primárias, distinguindo factos confirmados de incertezas.

É precisamente porque vivemos numa época em que as fronteiras entre realidade e ficção se dissolvem que a "vontade" humana de discernir a verdade tornou-se mais importante do que nunca.

---

## Referências

- National Institute of Standards and Technology (NIST), [Understanding the Gaps: A Study on Deepfake Detection Challenges](https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=959128).
- C2PA, [C2PA and Content Credentials Explainer](https://spec.c2pa.org/specifications/specifications/2.4/explainer/).
- C2PA, [Frequently Asked Questions](https://c2pa.org/faqs/).
- Speth et al. (2022), [Digital and Physical-World Attacks on Remote Pulse Detection](https://openaccess.thecvf.com/content/WACV2022/papers/Speth_Digital_and_Physical-World_Attacks_on_Remote_Pulse_Detection_WACV_2022_paper.pdf).
