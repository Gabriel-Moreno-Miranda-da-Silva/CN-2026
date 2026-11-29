## 1. Apresentação da Obra

* **Obra:** *Jujutsu Kaisen* (Mangá e Anime)
* **Autor:** Gege Akutami
* **Elemento Analisado:** A aplicação neutra da técnica inata utilizada pelo personagem Satoru Gojo.

Na obra, Satoru Gojo possui a habilidade de manipular o espaço. A aplicação neutra dessa técnica cria uma barreira invisível ao seu redor: qualquer objeto, ataque ou pessoa que tente tocá-lo torna-se cada vez mais lento à medida que se aproxima, parecendo parar completamente antes de atingi-lo.

---

## 2. Como a Referência é Feita

Na narrativa, o próprio autor utiliza conceitos explícitos de análise matemática para explicar que o "Infinito" de Gojo **não é uma parede física**, mas sim a manifestação real de uma **série infinita convergente** e do **Paradoxo de Aquiles e a Tartaruga**, formulado pelo filósofo grego Zenão de Eleia.

A lógica apresentada na obra funciona da seguinte maneira:
1. O espaço finito entre um atacante e Gojo é subdividido infinitamente.
2. Para percorrer uma distância $D$, um objeto precisa primeiro percorrer metade dessa distância ($\frac{D}{2}$).
3. Em seguida, precisa percorrer metade da distância restante ($\frac{D}{4}$), depois $\frac{D}{8}$, $\frac{D}{16}$, e assim sucessivamente até o infinito.
4. Gojo traz essa abstração matemática para a realidade física: o alvo é forçado a atravessar cada uma dessas infinitas subdivisões. Como há infinitos passos a serem percorridos em um espaço finito, a velocidade aparente do objeto decai exponencialmente, tendendo a zero sem nunca alcançar o ponto de contato ($d = 0$).

---

## 3. O que da Matemática e do Cálculo Numérico Isso Reflete?

A técnica ilustra pilares do Cálculo Diferencial e Integral:

### A. Séries Infinitas Convergentes
O fenômeno descreve exatamente uma série geométrica convergente. Se considerarmos a distância inicial como $1$ unidade, a soma das frações percorridas é dada por:

$$\sum_{n=1}^{\infty} \frac{1}{2^n} = \frac{1}{2} + \frac{1}{4} + \frac{1}{8} + \frac{1}{16} + \dots = 1$$

Embora o número de termos ($n$) seja infinito, a soma converge para um valor finito ($1$). Na ficção, Gojo manipula o tempo/espaço necessário para iterar sobre cada termo $n$ da série, impedindo que o limite $n \to \infty$ seja atingido.

### B. Limites e Comportamento Assintótico
Se modelarmos a posição $x(t)$ de um projétil em direção a Gojo (localizado em $x = 0$) em função do tempo $t$, a técnica impõe um decaimento assintótico:

$$\lim_{t \to \infty} x(t) = 0, \quad \text{com } x(t) > 0 \ \forall t \in \mathbb{R}$$

O objeto aproxima-se arbitrariamente de zero (a vizinhança infinitesimal de Gojo), mas o ponto $x = 0$ funciona como uma assíntota horizontal inalcançável.

## 4. Conclusão

A obra *Jujutsu Kaisen* transforma conceitos — como a divisibilidade infinita do contínuo e a convergência de séries — em uma mecânica visualmente intuitiva.