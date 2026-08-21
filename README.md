### Tema da Página
* **Adoção e Resgate Animal:** A página foi criada para a ONG PetDog (localizada em Campo Grande/MS), com o objetivo de apresentar a missão da organização, exibir animais disponíveis para adoção, oferecer formas de ajuda/doação e fornecer informações de contato.

---

### Cores Escolhidas
* **Verde Escuro (`#2e7d32` e `#003f08`):** Utilizado no cabeçalho e nas bordas.
* **Tons Amarelados (`#fdff8f` e `burlywood` / `#AE794B`):** Aplicados nos fundos dos blocos (`<div>`), seção de ajuda e rodapé porque ficou show.
* **Laranja (`rgb(255, 174, 0)` e `rgb(192, 109, 0)`):** Utilizado para destacar os links de navegação (`<a>` e `<nav>`).
* **Fundo Branco (`#fafafa`) e Texto Escuro (`#121312` / `#050505`):** porque falaram que tava feio, verde e azul.

---

### Seletores Utilizados
* **Seletor Universal (`*`):** Utilizado para redefinir o comportamento de dimensionamento do *Box Model*.
* **Seletores de Tag/Elemento (`body`, `header`, `nav`, `main`, `div`, `h2`, `img`, `footer`, `a`):** Utilizados para aplicar regras globais em elementos estruturais específicos.
* **Seletor de Classe (`.interativo`):** Utilizado para estilizar seções de destaque.
* **Seletor de ID (`#ajuda`):** Utilizado para estilizar de forma única a seção de formas de ajuda.
* **Seletores Aninhados/Descendentes (`header a`):** Aplicado especificamente aos links dentro do cabeçalho.

---

### Aplicação de Margin, Padding e Border
* **`margin`:**
  * Aplicado no `body` (`margin: 20px`) para afastar o conteúdo das bordas do navegador.
  * Aplicado nas `div`s (`margin-top: 15px`) e no `footer` (`margin-top: 20px`) para criar espaçamento vertical entre as seções.
* **`padding`:**
  * Aplicado em `header`, `div` e `#ajuda` (`padding: 15px`) para afastar o texto interno das bordas de cada container.
* **`border`:**
  * Aplicado nas seções da classe `.interativo` (`border: 5px solid #003f08`) e no ID `#ajuda` (`border: 5px solid #AE794B`) para contornar e destacar cada bloco de conteúdo.

---

### Utilização do Box Model
* O Box Model foi configurado globalmente usando o seletor universal com `box-sizing: border-box;`. 
* Isso garante que os valores de `padding` e `border` sejam incluídos no cálculo da largura e altura totais dos elementos, evitando que os containers quebrem o layout ou fiquem maiores do que o planejado ao adicionar bordas e espaçamentos internos.

---

### Dificuldade Encontrada e Solução
* **Dificuldade:** Colocar as imagens um do lado da outra/ As bordas e as separações.
* **Solução:** não consegui, o senhor explico mas não lembrei de uma unica palavra e fiquei com preguiça/vi na documentação da linguagem css.
