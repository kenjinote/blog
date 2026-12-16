---
slug: content-credentials-c2pa-explained
title: "Content Credentials e C2PA: Comprovando a Origem de Imagens de IA com Criptografia"
description: "A C2PA registra e permite verificar declarações de proveniência; ela não determina, por si só, se o conteúdo é verdadeiro."
categories: ["technology", "security"]
tags: ["tech", "security", "c2pa", "ai"]
date: 2026-09-25T16:29:55+09:00
image: eyecatch.jpg
---

## 1. O Contexto da Content Authenticity Initiative (CAI) e C2PA

Nos últimos anos, a tecnologia de síntese de imagens, áudio e vídeo por IA generativa evoluiu drasticamente. Embora essa inovação tecnológica traga novos métodos de expressão para os criadores, ela também facilita a geração de deepfakes extremamente sofisticados, tornando-se um problema social que ameaça a integridade do espaço de informações. Com o receio de disseminação de fake news, fraudes e manipulação da opinião pública, garantir a confiabilidade dos conteúdos digitais tornou-se uma tarefa urgente.

Para enfrentar esse desafio, a Adobe fundou a "Content Authenticity Initiative (CAI)" em 2019. A CAI busca facilitar o registro e a verificação da proveniência, em vez de decidir se uma mídia é "autêntica". Em 2021, Adobe, Arm, Intel, Microsoft e Truepic cofundaram a "Coalition for Content Provenance and Authenticity (C2PA)" para desenvolver especificações técnicas abertas de registro e verificação de informações de proveniência. A CAI apoia uma comunidade e ferramentas de código aberto; a C2PA desenvolve o padrão técnico.

## 2. Detecção (Detection) vs Proveniência (Provenance)

Nas contramedidas contra deepfakes, as abordagens geralmente se dividem em duas categorias: "detecção" e "comprovação de proveniência".

A **Detecção (Detection)** é uma técnica que analisa a posteriori, usando modelos de IA e tecnologias de análise de imagem, se o conteúdo contém vestígios de manipulação artificial (como bordas de pixels não naturais ou reflexos de luz que contrariam as leis da física). No entanto, a evolução da tecnologia de geração sempre parece superar a tecnologia de detecção em um jogo de "gato e rato", e considera-se matematicamente difícil detectar com 100% de certeza fakes gerados por algoritmos desconhecidos.

Por outro lado, a abordagem de **registro e verificação de proveniência** da C2PA assina criptograficamente declarações e registros de processamento associados ao conteúdo para que alterações posteriores possam ser detectadas. A assinatura ajuda a verificar a integridade das declarações registradas e a credencial do signatário; não prova que um evento retratado seja verdadeiro nem que o registro esteja completo. Em fluxos de trabalho comuns, essas informações são associadas ao conteúdo como metadados, que podem ser perdidos. Algumas implementações as combinam com marcas d'água; os métodos não são necessariamente substitutos.

## 3. Estrutura de Dados C2PA: Manifest Store, Ingredients, Assertions

Na especificação C2PA, as informações de proveniência do conteúdo são encapsuladas em uma estrutura de dados chamada "Manifest" (Manifesto). Se houver vários históricos de edição, eles são agrupados como um "Manifest Store".

- **Manifest Store**: Um contêiner para Manifests associados ao ativo. Em geral, o último Manifest é considerado ativo. Manifests associados aos materiais (Ingredients) também podem ser preservados.
- **Manifest**: Um conjunto de informações referentes a um único evento de criação ou edição.
- **Assertions**: Declarações individuais sobre um ativo incluídas em um Manifest. Exemplos incluem informações sobre ferramentas ou câmeras, ações de edição e vínculos criptográficos ao conteúdo. O que é registrado depende do gerador e do fluxo de trabalho; não há garantia de que criador, localização ou indicação de geração por IA estejam incluídos.
- **Ingredients**: Informações de proveniência dos materiais (como imagens originais) usadas durante a edição. Quando várias imagens são compostas, cada imagem é registrada no Manifest como um Ingredient, formando uma complexa árvore genealógica.

O Manifest Store é serializado no formato **JUMBF**, e muitas Assertions padronizadas são serializadas em CBOR conforme a especificação. Algumas Assertions usam JSON ou JSON-LD. Portanto, os dados de proveniência da C2PA como um todo não são descritos em JSON-LD.

```mermaid
graph TD
    A["Original Photo (Manifest A)"] -- "Ingredient" --> C["Edited Image (Manifest C)"]
    B["AI Generated Element (Manifest B)"] -- "Ingredient" --> C
    C -- "Published" --> D["Final Content with Manifest Store"]
```

## 4. Vínculo Criptográfico: Hashes e Detecção de Adulteração

Uma característica importante da C2PA é vincular criptograficamente as declarações de um Manifest a um ativo. Um Manifest padrão inclui um vínculo forte (hard binding) que verifica os dados ou a estrutura do ativo conforme o formato do arquivo. Funções hash são usadas para detectar alterações, não para impedir adulteração.

O vínculo forte calcula hashes das partes relevantes do ativo; o Claim inclui referências e hashes das Assertions, e a Claim Signature assina o Claim. Os detalhes de validação dependem do formato do arquivo e do tipo de Assertion. Uma **Merkle Tree (árvore de Merkle)** não é uma estrutura universal obrigatória para todas as imagens ou Ingredients da C2PA; por exemplo, alguns métodos de hash para mídia BMFF a utilizam.

Se dados cobertos por um vínculo ou declaração assinada forem alterados após a assinatura, a validação do vínculo ou da assinatura falhará. É necessário um validador compatível com C2PA para fazer essa verificação; a apresentação dos resultados e a avaliação de confiança também dependem da implementação e da configuração do validador.

## 5. Infraestrutura de Chave Pública (PKI) e Assinaturas Digitais

Além de garantir a consistência dos dados com valores de hash, assinaturas digitais são usadas para provar que o Manifest foi criado por uma "entidade confiável" (software, dispositivo de câmera ou serviço de assinatura).

A C2PA usa **certificados X.509** como credenciais dos signatários. Entre os algoritmos aceitos pela especificação estão ECDSA, RSA-PSS e Ed25519; a especificação atual também inclui o algoritmo de assinatura pós-quântica ML-DSA. As credenciais e os algoritmos aceitos dependem da versão da especificação e da política do validador.

1. **Geração da assinatura**: O gerador assina o Claim com uma chave privada. Assinar não é criptografar; não oculta informações.
2. **Credenciais**: Uma credencial que contém a chave pública do signatário é associada à assinatura. Quando são usados certificados X.509, a cadeia de certificados e as informações de revogação também podem ser verificadas.
3. **Verificação**: O validador verifica a assinatura e o vínculo e avalia o signatário conforme as âncoras de confiança e políticas configuradas. A C2PA não exige uma Trust List universal nem uma política de confiança única para todos os validadores.

Uma assinatura aceita pode mostrar que o Claim foi assinado com uma chave correspondente a uma credencial e que os dados abrangidos não foram alterados após a assinatura. Ela não prova matematicamente que seja verdadeira uma declaração sobre um produto ou método de captura, nem que a cena real tenha sido registrada fielmente.

## 6. Integração de hardware: assinatura na captura e proteção de chaves

Além da assinatura no nível do software (por exemplo, ao exportar um software de edição de imagem), é dada grande importância à implementação C2PA no nível do hardware no dispositivo de captura, que é a "fonte" da informação.

Alguns fluxos de captura permitem que um dispositivo compatível assine informações de proveniência no momento da captura. Uma implementação pode usar hardware seguro ou um TEE para proteger as chaves, mas a especificação C2PA não exige uma arquitetura de câmera nem um método específico de proteção de chaves.

Uma assinatura no momento da captura pode fornecer uma declaração verificável sobre o signatário ou o fluxo de captura. Por si só, ela não garante que a cena real tenha sido registrada com precisão nem que a imagem não tenha sido editada depois por outro caminho.

## 7. Método de Incorporação: JUMBF (JPEG Universal Metadata Box Format)

Como o Manifest Store gerado e a assinatura criptográfica são armazenados no arquivo? Para suportar vários formatos de arquivo (JPEG, PNG, WebP, MP4, etc.), a C2PA utiliza um formato de contêiner padronizado, o **JUMBF (ISO/IEC 19566-5)**.

O JUMBF é um padrão que define caixas de metadados hierárquicas e extensíveis (Box) em dados binários.
Por exemplo, em JPEG, o Manifest Store da C2PA é incorporado como JUMBF em segmentos marcadores `APP11`. Um software sem suporte à C2PA pode não reconhecer esses dados; portanto, os efeitos na exibição e na preservação dos metadados dependem da implementação do software.

## 8. Adoção no Mundo Real e Desafios (Real-world Adoption)

A compatibilidade com C2PA está se desenvolvendo em ferramentas de criação, câmeras, validadores e serviços de distribuição. O escopo do suporte e as informações visíveis aos usuários variam conforme o produto. A presença de dados de proveniência em um arquivo e a exibição de explicações consistentes aos leitores pelas plataformas são desafios distintos. A adoção muda com o tempo; afirmações sobre produtos específicos devem incluir fontes oficiais e a data da consulta.

Um desafio é a perda de metadados por recompressão, conversão de formato ou processamento de privacidade, o que pode impedir o acesso às informações de proveniência no arquivo. O tratamento varia conforme o serviço, portanto a remoção não ocorre sempre. A C2PA inclui vínculos flexíveis para localizar versões derivadas e mecanismos de referência a dados de proveniência externos, mas não garante que a proveniência original possa ser sempre recuperada.

## 9. Vulnerabilidades e Mitigações (Vulnerabilities and Mitigations)

Embora seja criptograficamente robusto, o C2PA apresenta vários vetores de ataque possíveis como um sistema completo.

1. **Buraco Analógico (Analog Hole)**: O ato de exibir uma imagem capturada por uma câmera compatível com C2PA em um monitor e fotografá-la novamente com outra câmera. Ou, tirar uma captura de tela de uma imagem com uma assinatura C2PA. Isso corta a proveniência.
   * **Mitigação**: Alguns projetos combinam marcas d'água com vínculos flexíveis. Eles podem ajudar a localizar informações de proveniência candidatas, mas não garantem uma correspondência exata nem a recuperação do registro original. Marcas d'água também podem se perder em cópias ou conversões, ou ser detectadas incorretamente.
2. **Comprometimento do Certificado**: Se a chave privada usada para a assinatura vazar, um indivíduo mal-intencionado poderá falsificar uma ferramenta legítima e adicionar informações falsas de proveniência.
   * **Mitigação**: Verificar a revogação de credenciais conforme a infraestrutura de confiança e usar mecanismos que validem o momento da assinatura. Os métodos e resultados dependem da credencial, da lista de confiança e da política do validador; os validadores não usam todos as mesmas informações de revogação.
3. **Abuso de UI/UX**: Explorar o fato de os usuários acreditarem incondicionalmente na marca de seleção verde (o ícone de Content Credentials) para adicionar um manifesto que parece correto, mas é vazio de conteúdo.
   * **Mitigação**: Os visualizadores devem distinguir os resultados de assinatura, vínculo e confiança, sem apresentar uma assinatura válida como prova de que o conteúdo é verdadeiro.

## 10. Especificações Futuras e Perspectivas (Future Specs)

A especificação C2PA continua evoluindo. O status dos recursos a seguir deve ser verificado conforme a versão da especificação e as implementações, em vez de serem apresentados simplesmente como propostas futuras.

- **Soft Binding (vínculo flexível)**: Mecanismos como hashes perceptivos e marcas d'água podem relacionar um Manifest a uma versão derivada cujos bits são diferentes. Eles não substituem os vínculos fortes (hard bindings) como prova de integridade; também é preciso considerar falsos positivos.
- **Vídeo e mídia ao vivo**: Também existem especificações para vídeo e mídia ao vivo. Os codecs e os recursos de geração e validação disponíveis dependem da versão da especificação e da implementação do produto.
- **Privacidade e ocultação (Redaction)**: Um Claim posterior pode ocultar algumas Assertions. Em geral, as informações ocultadas não podem ser lidas durante a validação, mas a ocultação não prova o conteúdo nem a exatidão dessas informações.

## Conclusão

Content Credentials e C2PA não são sistemas que determinam se uma mídia é verdadeira; são especificações para registrar e validar declarações de proveniência e assinaturas associadas ao conteúdo. Hashes e assinaturas digitais ajudam a verificar a integridade das informações registradas e as credenciais do signatário, mas não garantem automaticamente que o registro seja exato ou completo, nem que um evento real tenha ocorrido como mostrado. Os usuários devem considerar o que está sendo declarado, quem assinou e quais informações não foram registradas.

## Referências

- [C2PA Technical Specification 2.5](https://spec.c2pa.org/specifications/specifications/2.5/specs/C2PA_Specification.html)
- [C2PA Content Credentials](https://spec.c2pa.org/specifications/specifications/2.5/specs/ContentCredentials.html)
- [Content Authenticity Initiative: How it works](https://contentauthenticity.org/how-it-works)
