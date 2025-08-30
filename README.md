# Sistema Bancário em Python - POO

## 📚 Sobre o Projeto
Este projeto faz parte do **Santander Open Academy**, em parceria com a **Digital Innovation One (DIO)**.  
O desenvolvimento foi conduzido junto ao **professor Guilherme Arthur de Carvalho**, *Analista de Sistemas* (**@decarvalhogui**).

---

## 🎯 Objetivo Geral
Iniciar a modelagem do sistema bancário em **Programação Orientada a Objetos (POO)**.  
Adicionar classes para representar **clientes** e operações bancárias como **depósito** e **saque**.

---

## 📝 Desafio
Atualizar a implementação do sistema bancário para:

- Armazenar os dados de **clientes** e **contas bancárias** em **objetos** (e não mais em dicionários ou listas simples).
- Implementar o código seguindo o **modelo de classes UML** fornecido.
- Garantir que cada operação (depósito, saque, criação de conta, histórico) seja encapsulada em suas respectivas classes.

---

## ⭐ Desafio Extra
Após concluir a modelagem das classes e criação dos métodos:
- Atualizar os métodos que tratam as opções do menu, para que funcionem com as classes modeladas.

---

## 📌 Modelo UML
O sistema deve seguir a seguinte modelagem de classes:

![Modelo UML](/mnt/data/professor.png)

---

## 📂 Estrutura de Classes

### Classe `Cliente`
- Atributos: `endereco`, `contas`
- Métodos:
  - `realizar_transacao(conta, transacao)`
  - `adicionar_conta(conta)`

### Classe `PessoaFisica` (herda de Cliente)
- Atributos: `cpf`, `nome`, `data_nascimento`

### Classe `Conta`
- Atributos: `saldo`, `numero`, `agencia`, `cliente`, `historico`
- Métodos:
  - `saldo()`
  - `nova_conta(cliente, numero)`
  - `sacar(valor)`
  - `depositar(valor)`

### Classe `ContaCorrente` (herda de Conta)
- Atributos: `limite`, `limite_saques`

### Classe `Historico`
- Métodos:
  - `adicionar_transacao(transacao)`

### Interface `Transacao`
- Método: `registrar(conta)`

### Classe `Deposito` e `Saque` (implementam `Transacao`)
- Atributo: `valor`

---

## 🚀 Exemplo de Uso
```python
# Criando cliente
cliente = PessoaFisica(nome="João Silva", cpf="12345678901", data_nascimento="1990-01-01", endereco="Rua A, 100 - Centro")

# Criando conta
conta = ContaCorrente.nova_conta(cliente, 1)
cliente.adicionar_conta(conta)

# Realizando depósito
deposito = Deposito(200.0)
cliente.realizar_transacao(conta, deposito)

# Realizando saque
saque = Saque(50.0)
cliente.realizar_transacao(conta, saque)

# Consultando saldo
print(conta.saldo)
