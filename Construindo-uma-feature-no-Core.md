### 🎬 **Vamos Criar um Sistema de Pessoas e Dinheiro (Com Família!)**

Imagine que estamos criando um sistema para gerenciar pessoas, suas famílias e o dinheiro que elas possuem. O objetivo? Tornar o código limpo, organizado e, claro, **flexível**. Vamos fazer isso de forma simples e eficiente, sem cair em burocracia desnecessária. 😎

---

#### **Cenário:**

🔮 O problema: Precisamos de uma forma para **adicionar e remover dinheiro** das pessoas de maneira organizada. Mas não é só isso. Queremos que esse dinheiro seja tratado de duas formas diferentes: **limpo** e **sujo**. Por que? Bem, talvez o dinheiro limpo seja o "dinheiro oficial", e o sujo seja algo mais... "informal", digamos. 🤔

💡 A solução: **Portas**! Vamos criar portas que nos permitirão acessar as funcionalidades do core sem expor diretamente as classes. Isso vai manter o sistema seguro e modular, garantindo que apenas as funções necessárias sejam acessadas. 

Agora, vamos seguir o **passo a passo** de como construir isso!

---

### **1. Definindo a Classe Principal: Pessoa**

Aqui começamos com o nosso objeto principal, a `Pessoa`. Cada pessoa tem um `nome`, uma `idade`, e claro, um valor em `dinheiro`. Além disso, ela tem a função `addMoney`, que vai permitir adicionar dinheiro à pessoa. Simples, mas já começa a ficar interessante!

```ts
// 📁 classes/Pessoa.ts
class Pessoa {
  nome: string;
  idade: number;
  dinheiro: number;

  constructor(nome: string, idade: number, dinheiro: number) {
    this.nome = nome;
    this.idade = idade;
    this.dinheiro = dinheiro;
  }

  addMoney(amount: number) {
    this.dinheiro += amount;
  }
}

export default Pessoa;
```

---

### **2. Criando a Primeira Porta: moneyPort**

Agora que temos a classe `Pessoa`, precisamos de uma forma fácil e organizada de interagir com o dinheiro das pessoas. Por isso, criamos a `moneyPort`, uma porta que permite adicionar dinheiro de forma limpa e controlada.

```ts
// 📁 ports/moneyPort.ts
import Pessoa from "../classes/Pessoa";

const moneyPort = {
  addMoney: (user: Pessoa, amount: number) => user.addMoney(amount),
};

export default moneyPort;
```

Mas até aqui, tudo está bem simples. Não é nada muito sofisticado, certo? Vamos melhorar!

---

### **3. Relacionando a Pessoa com a Família**

Agora, vamos adicionar um **novo elemento**: a `Familia`. A `Pessoa` vai passar a ter uma `familia`, e isso vai nos permitir adicionar funcionalidades como **adicionar membros** e **aumentar a fama da família**. Vamos fazer isso!

```ts
// 📁 classes/Familia.ts
import Pessoa from "./Pessoa";

class Familia {
  nome: string;
  membros: Pessoa[] = [];
  fama: number;

  constructor(nome: string, fama: number) {
    this.nome = nome;
    this.fama = fama;
  }

  addMembro(pessoa: Pessoa) {
    this.membros.push(pessoa);
  }

  removerMembro(pessoa: Pessoa) {
    this.membros = this.membros.filter((membro) => membro !== pessoa);
  }

  addFama(points: number) {
    this.fama += points;
  }
}

export default Familia;
```

Agora, cada `Pessoa` pode fazer parte de uma `Familia`, o que abre novas possibilidades para o sistema. Vamos dar um passo adiante e associar a `Pessoa` com a `Familia`.

---

### **4. Atualizando a Pessoa para Incluir Família**

Agora que temos a `Familia`, vamos atualizar a classe `Pessoa` para que cada pessoa possa ter uma `familia` à qual pertence. Simples e direto!

```ts
// 📁 classes/Pessoa.ts
import Familia from "./Familia";

class Pessoa {
  nome: string;
  idade: number;
  dinheiro: number;
  familia: Familia | null = null;

  constructor(nome: string, idade: number, dinheiro: number) {
    this.nome = nome;
    this.idade = idade;
    this.dinheiro = dinheiro;
  }

  addMoney(amount: number) {
    this.dinheiro += amount;
  }
}

export default Pessoa;
```

---

### **5. Criando uma Porta para Manipular Família**

Agora que a `Pessoa` tem uma `Familia`, precisamos de uma forma de interagir com essa família. O que acontece quando alguém **sai da família**? Ou quando queremos **adicionar** ou **remover** alguém? Criamos uma porta para facilitar esse tipo de manipulação!

```ts
// 📁 ports/userPort.ts
import Pessoa from "../classes/Pessoa";

const userPort = {
  sairDaFamilia: (user: Pessoa) => {
    if (user.familia) {
      user.familia.removerMembro(user);
      user.familia = null; 
      console.log(`Usuário ${user.nome} saiu da família.`);
    }
  },
};

export default userPort;
```

---

### **6. Introduzindo Tipos Específicos para Nome e Dinheiro**

Agora, vamos refinar um pouco mais o sistema. Em vez de ter apenas um `nome`, vamos criar um tipo para ele, com `nome` e `sobrenome` separados. E o dinheiro? Não será apenas um número! Vamos tratá-lo como um objeto que tem `dirty` e `clean`. Isso faz mais sentido quando queremos distinguir tipos de dinheiro.

```ts
// 📁 types/Tipos.ts
export interface Nome {
  nome: string;
  sobrenome: string;
}

export interface Dinheiro {
  dirty: number;
  clean: number;
}
```

---

### **7. Atualizando a Pessoa para Usar os Novos Tipos**

Agora, vamos atualizar a `Pessoa` para usar esses novos tipos e organizar o dinheiro em duas categorias: `dirty` e `clean`. Isso vai fazer o sistema muito mais flexível.

```ts
// 📁 classes/Pessoa.ts
import Familia from "./Familia";
import { Nome, Dinheiro } from "../types/Tipos";

class Pessoa {
  nome: Nome;
  idade: number;
  dinheiro: Dinheiro;
  familia: Familia | null = null;

  constructor(nome: Nome, idade: number, dinheiro: Dinheiro) {
    this.nome = nome;
    this.idade = idade;
    this.dinheiro = dinheiro;
  }

  addMoney(amount: number, tipo: "clean" | "dirty") {
    this.dinheiro[tipo] += amount;
  }

  removeMoney(amount: number, tipo: "clean" | "dirty") {
    this.dinheiro[tipo] -= amount;
  }
}

export default Pessoa;
```

---

### **8. Atualizando a Porta de Dinheiro para Trabalhar com Objetos em Cascata**

Agora, vamos atualizar o `moneyPort` para usar objetos em cascata. Ou seja, em vez de só adicionar dinheiro, podemos fazer isso de forma mais estruturada com `money.clean.add` e `money.dirty.add`. Tudo isso se encaixa!

```ts
// 📁 ports/moneyPort.ts
import Pessoa from "../classes/Pessoa";

const moneyPort = {
  clear: {
    add: (user: Pessoa, amount: number) => user.addMoney(amount, "clean"),
    remove: (user: Pessoa, amount: number) => user.removeMoney(amount, "clean"),
  },
  dirty: {
    add: (user: Pessoa, amount: number) => user.addMoney(amount, "dirty"),
    remove: (user: Pessoa, amount: number) => user.removeMoney(amount, "dirty"),
  },
};

export default moneyPort;
```

---

### 💡 **Agora entenda o uso da arquitetura !!!**

Tudo o que fizemos tem um motivo. A arquitetura que criamos não é só para "seguir um padrão", mas **para facilitar o uso e manter a flexibilidade**.

- **Classes** como `Pessoa` e `Familia` representam os objetos do mundo real, com seus atributos e comportamentos.
- **Portas** são o meio pelo qual interagimos com esses objetos de forma controlada e simples.
- **Tipos** garantem que estamos tratando as informações da forma certa, sem confusão.

E o melhor de tudo: à medida que o sistema cresce, podemos adicionar novos tipos, funções e comportamentos sem quebrar a estrutura existente. **Organização e flexibilidade** são a chave! E, claro, sem perder a simplicidade. 😄