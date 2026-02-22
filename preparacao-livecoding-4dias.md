# Plano de preparação – Live coding Java / Spring / Kafka (4 dias)

---

## Informações da entrevista (agenda)

### Link e equipamento
- **Meet:** meet.google.com/cms-iyvk-tif | **Phone (AR):** +54 11 3986-3700 | **PIN:** 2107498214158
- **Obrigatório:** internet estável, microfone, **câmera ligada** (não pode desligar), **notebook ou PC** (evitar celular)

### Estrutura da entrevista
- Conceitos fundamentais de cada tecnologia + **perguntas situacionais** com foco no **“o quê” e no “porquê”** das suas respostas.
- **Exercícios ou desafios ao vivo** compartilhados na tela; duração típica **até ~30 minutos** (pode variar por perfil/tecnologia).

### Tipos de desafio (podem aplicar um ou mais)
| Tipo | O que esperam |
|------|----------------|
| **Code Challenges** | Exercícios de código; boas práticas; algoritmos e cenários de resolução de problemas |
| **Data Challenges** | Cenários com **SQL**; conhecimento e fluência em consultas |
| **System Design** | Princípios de desenho de sistemas e tomada de decisão |
| QA / QA Automation | (para perfis QA; não é o foco da sua vaga) |

### Repositório público (importante)
- **Quando houver Live Challenge:** você precisará criar um **repositório público** e colocar o código lá.
- Manter o repositório **público** depois da entrevista ajuda a ser considerado para outras posições.
- **Dica:** deixe um repo público pronto (vazio ou com um projeto básico Java/Spring) para compartilhar no fim da entrevista.

### Dicas deles para sucesso
- Ambiente **configurado** para a tecnologia (Java, Spring, etc.) para facilitar compartilhar com o entrevistador.
- Ter um **repositório público** disponível no fim para enviar ao entrevistador.
- **Praticar antes**, principalmente code challenges (raciocínio e demonstração de conhecimento).

### Outros
- A entrevista **será gravada** (segurança e confiabilidade para ambos os lados).

---

## Mensagem recebida (foco)
- Rever **conceitos principais da vaga** (job description)
- Completar o **code challenge no tempo**
- Dar **profundidade teórica** e responder ao **“o quê” e “porquê”**

---

## Dia 1: Java core + HackerRank (fundamentos e arrays/strings)

### Teoria (revisar para “profundidade teórica”)
- [ ] **OOP:** encapsulamento, herança, polimorfismo, abstração; diferença interface vs classe abstrata
- [ ] **Collections:** `List` vs `Set` vs `Map`; quando usar `ArrayList`, `LinkedList`, `HashMap`; complexidade básica (get, put, contains)
- [ ] **Streams (Java 8+):** `map`, `filter`, `reduce`, `collect`; optional
- [ ] **Comparable vs Comparator** (ordenar listas/objetos)
- [ ] **Imutabilidade:** `String` imutável; `final` em variáveis e referências
- [ ] **Equals & hashCode:** contrato; uso em `HashMap`/`HashSet`

### HackerRank (treino prático)
- [ ] **Arrays:** soma, máximo/mínimo, inversão, dois ponteiros
- [ ] **Strings:** contagem de caracteres, palíndromo, substring
- [ ] **Loops e condicionais** com `Scanner` (ler `n`, depois `n` valores) – como o que você já fez

### Dica de tempo
- Ler o enunciado 2x; identificar entrada/saída; escrever em português os passos ( pseudocódigo ) antes de codar.

---

## Dia 2: Java intermediário + estruturas de dados

### Teoria
- [ ] **Exceções:** checked vs unchecked; quando usar `try-catch`; não engolir exceção
- [ ] **Concorrência básica:** `synchronized`, `volatile`; risco de race condition
- [ ] **Thread safety:** `StringBuilder` vs `StringBuffer`; coleções thread-safe (`ConcurrentHashMap`, etc.)
- [ ] **Generics:** `List<String>`, limites (`extends`, `super`); type erasure (conceito)
- [ ] **SOLID (resumo):** pelo menos S (uma responsabilidade) e D (depender de abstrações)

### HackerRank / desafios
- [ ] **Listas:** percorrer, filtrar, ordenar (Comparator), agrupar (Map)
- [ ] **HashMap:** contagem de frequência, dois números que somam X
- [ ] **Recursão simples:** fatorial, Fibonacci (e por que iterativo pode ser melhor)

### Boas práticas no código
- Nomes claros; métodos curtos; evitar números mágicos (constantes nomeadas).

---

## Dia 3: Spring + Kafka (teoria para profundidade)

### Spring (conceitos que costumam cair)
- [ ] **IoC e DI:** container gerencia objetos; injeção por construtor vs setter vs campo
- [ ] **Beans:** escopo (singleton, request, etc.); `@Component`, `@Service`, `@Repository`, `@Controller`
- [ ] **Spring Boot:** auto-configuration; `application.properties`/`application.yml`
- [ ] **REST:** `@RestController`, `@GetMapping`/`@PostMapping`; status HTTP; DTOs
- [ ] **Camadas:** Controller → Service → Repository; por que separar
- [ ] **Transações:** `@Transactional`; propagação básica (REQUIRED); rollback

### Kafka (conceitos que costumam cair)
- [ ] **Papel:** mensageria assíncrona; desacoplamento entre produtores e consumidores
- [ ] **Conceitos:** topic, partition, offset; consumer group; broker
- [ ] **Garantias:** at-least-once, at-most-once, exactly-once (conceito)
- [ ] **Spring Kafka:** `@KafkaListener`; producer; serialização (JSON)
- [ ] **Quando usar:** eventos, logs, integração entre serviços

### Prática rápida
- [ ] Escrever em palavras: “Como um REST em Spring recebe um POST e publica uma mensagem no Kafka?”
- [ ] Desenhar fluxo: Cliente → Controller → Service → Kafka Producer; Consumer → Service → DB (se aplicável).

### SQL (Data Challenges – revisão rápida)
- [ ] **SELECT, WHERE, ORDER BY, LIMIT**
- [ ] **JOIN:** INNER, LEFT; quando usar cada um
- [ ] **Agregação:** COUNT, SUM, AVG, GROUP BY, HAVING
- [ ] **Subqueries** simples (SELECT dentro de WHERE ou FROM)

### System Design (princípios e decisões)
- [ ] **Escalabilidade:** vertical vs horizontal; stateless para escalar
- [ ] **Desacoplamento:** mensageria (Kafka) vs chamadas síncronas (REST)
- [ ] **Resiliência:** retry, circuit breaker, dead letter; por que não depender de um único ponto
- [ ] Frase-chave: “Desenho pensando em escalar, falhar de forma controlada e manter o sistema compreensível.”

---

## Dia 4: Integração + simulados + Scanner/IO

### Revisão geral
- [ ] Reler a **job description** e anotar termos: Java, Spring, Kafka, REST, mensageria, etc.
- [ ] Preparar 2–3 frases para cada: “O que é Spring?”, “O que é Kafka e quando usar?”, “Diferença entre REST síncrono e mensageria assíncrona?”

### HackerRank / code challenge (simulado de tempo)
- [ ] 1 problema de **array ou string** (30–45 min)
- [ ] 1 problema que use **Map ou List** (30–45 min)
- [ ] Treinar **entrada/saída:** `Scanner` (`nextInt()`, `nextLine()`), ler `n` e depois `n` linhas

### Checklist no dia da prova
- Entender entrada e saída antes de codar
- Escrever passos em português ou pseudocódigo
- Testar com o exemplo do enunciado
- Nomes claros e código legível (quem corrige também lê)

---

## Tópicos HackerRank úteis (por nome no site)

- **Java:** Introduction, Strings, BigNumber, Data Structures, Object Oriented Programming
- **Problem Solving:** (qualquer linguagem) Arrays, Sorting, Hash Tables, String Manipulation

---

## Respostas com “profundidade teórica” (exemplos)

- Não só “Spring é um framework”. Dizer: “Spring é um framework que oferece IoC e DI: o container gerencia o ciclo de vida dos beans e injeta dependências, o que facilita testes e desacoplamento.”
- Não só “Kafka envia mensagens”. Dizer: “Kafka é um broker de mensagens distribuído; mensagens são organizadas em tópicos e partições; consumidores leem por offset e podem trabalhar em grupo para escalar.”

---

## Checklist – Dia da entrevista

- [ ] **Equipamento:** internet estável, microfone OK, câmera ligada, usar laptop/PC
- [ ] **Ambiente:** IDE/editor e projeto Java (ou Spring) aberto e funcionando para compartilhar tela
- [ ] **Repositório:** ter um repo público (GitHub) pronto para criar o desafio ou para compartilhar no fim
- [ ] **Mentalidade:** responder sempre o **“o quê”** e o **“porquê”**; em código, pensar em boas práticas e nomes claros
- [ ] **Desafio ao vivo:** ler bem o enunciado; explicar em voz alta o que vai fazer antes de codar; manter calma – a gravação é rotina deles

Boa sorte no processo. 🚀
