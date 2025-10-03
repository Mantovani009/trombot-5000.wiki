# Projeto de Robô – TrombOt500

## 1. Objetivo do Projeto
O **TrombOt500** é um robô autônomo capaz de **desviar de obstáculos** utilizando sensores e motores controlados por um microcontrolador.  
O projeto envolve tanto a **simulação no Tinkercad** quanto a **montagem física** e testes finais.

---

## 2. Lista de Materiais
| Componente | Quantidade | Observações |
|------------|------------|-------------|
| Arduino Uno | 1 | Microcontrolador |
| Sensor ultrassônico HC-SR04 | 1 | Para detecção de obstáculos |
| Sensor IR | Opcional | Para linha ou obstáculos adicionais |
| Motor DC | 2 | Com rodas acopladas |
| Driver de motor L298N | 1 | Controla motores DC |
| Bateria 9V ou pack | 1 | Alimentação do robô |
| Cabos jumper | Vários | Para conexões na protoboard |
| Placa de prototipagem (breadboard) | 1 | Montagem inicial |
| LEDs, resistores, botões | Variável | Componentes auxiliares |
| Ferramentas | 1 conjunto | Ferro de solda, alicate, chave de fenda, etc. |

---

## 3. Diagrama Elétrico
- Crie o diagrama no **Tinkercad**.  
- Conexões principais:  
  - Sensores conectados aos pinos digitais do Arduino  
  - Motores conectados ao driver L298N  
  - Alimentação conectada corretamente ao Arduino e driver  
- Exporte ou tire **prints** do diagrama para anexar à documentação.

---

## 4. Lógica de Funcionamento
1. O sensor ultrassônico detecta obstáculos à frente.  
2. Quando um obstáculo é detectado a menos de 10 cm:  
   - O robô decide desviar para a esquerda ou direita.  
3. Se não houver obstáculos, o robô continua em linha reta.  

### Fluxograma da Lógica

---

## 5. Montagem Passo a Passo

### 5.1 Simulação no Tinkercad
1. Conecte todos os sensores e motores no Arduino virtual.  
2. Insira o código de controle da lógica.  
3. Teste todas as funções antes da montagem física.

### 5.2 Montagem Física
1. **Soldagem:**  
   - Soldar fios nos pinos do Arduino ou shields, se necessário.  
2. **Mecatrônica:**  
   - Montar o chassi, fixar motores e rodas.  
3. **Conexão de Cabos:**  
   - Ligar sensores, motores e driver conforme diagrama.  
4. **Alimentação:**  
   - Conectar bateria ou fonte ao robô.

---

## 6. Testes e Ajustes
- Testar cada função individualmente:  
  - Sensores detectando obstáculos corretamente  
  - Motores girando na direção certa  
- Ajustar:  
  - Distância mínima de detecção  
  - Velocidade dos motores  
  - Ângulo de desvio do robô  

- Registrar resultados e tirar fotos da montagem final.  

---

## 7. Documentação / Wiki
- Todas as etapas devem ser registradas em uma **wiki ou repositório**, incluindo:  
  - Lista de materiais  
  - Diagrama elétrico  
  - Código do Arduino  
  - Fotos da simulação e montagem física  
  - Testes e ajustes finais  

---
Robo Desvia 🤖
📌 Visão Geral

O Robo Desvia é um projeto em desenvolvimento nas aulas de Robótica e Eletrônica no SENAC.
A proposta é criar um robô capaz de se movimentar e desviar de obstáculos, aplicando conceitos de montagem, soldagem e eletrônica básica.

Robo Desvia 🤖
📌 Visão Geral

O Robo Desvia é um projeto em desenvolvimento nas aulas de Robótica e Eletrônica no SENAC.
A proposta é criar um robô capaz de se movimentar e desviar de obstáculos, aplicando conceitos de montagem, soldagem e eletrônica básica.

🚧 Status do Projeto

🔧 Ainda em construção

Estrutura montada parcialmente

Parte elétrica em andamento

Ajustes e testes pendentes

🛠️ Materiais Utilizados até agora

Fios

Estanho para solda

Rodas

Chassi do robô

Parafusos

Baterias / Pilhas

Suporte para pilhas

Motores

⚡ Etapas de Montagem
✅ Já concluído

Montagem do chassi

Fixação das rodas e motores

Primeiras soldagens dos fios

🔜 Próximos passos

Finalizar a instalação do suporte de pilhas

Organizar a fiação

Testar movimentação básica

