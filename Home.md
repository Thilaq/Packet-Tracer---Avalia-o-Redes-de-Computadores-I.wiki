-------------------------------------------------------------
                        Instituto Federal de Educação, Ciência e Tecnologia do Maranhão (IFMA)
-------------------------------------------------------------
Nome: Thiago Lima de Aquino
Matrícula: [Número da Matrícula]
Curso: Ciência da Computação
Disciplina: Redes de Computadores I
Professor: Paulo Henrique Sousa Barbosa

**Introdução:**

Caro Professor Paulo Henrique Sousa Barbosa,

Espero que este documento encontre-o bem. A seguir, apresento as respostas referentes às atividades propostas na disciplina Redes de Computadores I. Estou dedicando-me ao máximo para compreender os conceitos e aplicá-los da melhor maneira possível.

Atenciosamente,
Thiago Lima de Aquino

1) Na Empresa EHNOS, o proprietário quer que todos os computadores da empresa estejam
conectados em rede com internet. Diante de problema, contratou você que é o responsável
por tecnologia para organizar e montar toda a rede!
O proprietário disse em uma conversa com você que são 25 computadores. E ele pergunta a
você o que é preciso para que ele possa montar toda a rede e também confirmou que quer
todo o desenho (layout) de como vai ficar toda a estrutura e ele também quer uma rede
rápida para transferir muitos arquivos.
Notas importantes que devem ser tomadas:
**Quais os equipamentos necessários?**
- Computadores: Os computadores podem ser de qualquer marca ou modelo, mas é recomendado o uso de computadores com sistema operacional Windows, Linux ou macOS. O sistema operacional deve suportar redes locais.
Roteador: O roteador é responsável por conectar a rede à internet. Ele deve ter pelo menos 2 portas LAN para conectar os computadores à rede local.
Switches: Os switches são responsáveis por interconectar os computadores na rede local. Eles devem ter pelo menos 4 portas LAN cada.
Hubs: Os hubs são dispositivos mais simples que os switches e são menos recomendados para redes de grande porte. Eles podem ser usados para interconectar os switches.

**Qual o tipo de cabo que deve ser usado para este tipo de rede?**
- Os cabos de rede são responsáveis por conectar os dispositivos na rede. Devem ser usados cabos Cat 6 ou superior para garantir velocidades de transferência de dados rápidas.

**Qual sistema operacional as máquinas utilizarão?**
- sistema operacional Windows.

**Qual a configuração de rede que cada máquina deve possuir?**
Configuração de rede

- A configuração de rede de cada máquina deve ser a seguinte:

    Endereço IP: O endereço IP é um número único que identifica cada máquina na rede. Para a rede de 25 computadores, os endereços IP podem ser atribuídos da seguinte forma:

Rede 1 (10 computadores, Classe A):

10.0.0.1
10.0.0.2
...
10.0.0.10

Rede 2 (10 computadores, Classe B):

172.16.0.1
172.16.0.2
...
172.16.0.10

Rede 3 (5 computadores, Classe C):

192.168.1.1
192.168.1.2
...
192.168.1.5

    Máscara de rede: A máscara de rede é um número que define o tamanho da rede. Para a rede de 25 computadores, as máscaras de rede podem ser atribuídas da seguinte forma:

Rede 1 (10 computadores, Classe A):

255.0.0.0

Rede 2 (10 computadores, Classe B):

255.255.0.0

Rede 3 (5 computadores, Classe C):

255.255.255.0

    Gateway: O gateway é o endereço IP do roteador que conecta a rede à internet. O gateway deve ser o mesmo para todas as máquinas na rede.

    Servidor (opcional): Se você estiver usando um servidor, precisará atribuir um endereço IP, uma máscara de rede e um gateway ao servidor. Você também precisará configurar o servidor para acessar a internet e compartilhar os recursos que deseja compartilhar.


Tome nota:

a) A rede deverá ter endereços LAN das três classes: Rede 1 – 10 computadores, Classe A; Rede 2 – 10 computadores, Classe B; Rede 3 – 5 computadores, Classe C.

b) Interligar cada rede com 2 HUB's e 3 Switch's;

c) Realizar os testes de Ping entre todos os computadores e descrever os resultados (Resposta ou Tempo Esgotado).

d) Entre em modo simulação, realize os testes de Ping entre todos os computadores e descrever os resultados.

Conecte os switches ao roteador. Cada switch deve ser conectado a uma porta LAN do roteador.

![image](https://github.com/Thilaq/Packet-Tracer---Avalia-o-Redes-de-Computadores-I/assets/84451644/46b6e941-441e-4935-987c-306413c28f45)


Conecte os hubs aos switches. Cada hub deve ser conectado a duas portas LAN do switch.

![image](https://github.com/Thilaq/Packet-Tracer---Avalia-o-Redes-de-Computadores-I/assets/84451644/7edda11d-c48f-4316-a1c8-58c3bdd39ad8)


Conecte os computadores aos hubs. Cada computador deve ser conectado a uma porta LAN do hub.

![image](https://github.com/Thilaq/Packet-Tracer---Avalia-o-Redes-de-Computadores-I/assets/84451644/137c6cc8-9582-4c13-a457-7a4de5c34970)

Conecte os computadores aos Switches. Cada computador deve ser conectado a uma porta LAN do Switches.

![image](https://github.com/Thilaq/Packet-Tracer---Avalia-o-Redes-de-Computadores-I/assets/84451644/278171c7-ca85-4254-864f-c377c8378faf)


Configure o roteador. Isso inclui atribuição de um endereço IP ao roteador, configuração da máscara de rede e configuração do gateway.
![Captura de tela 2023-12-04 223407](https://github.com/Thilaq/Packet-Tracer---Avalia-o-Redes-de-Computadores-I/assets/84451644/479a204f-03cc-4e41-a285-a3f60b010577)

![Captura de tela 2023-12-04 223401](https://github.com/Thilaq/Packet-Tracer---Avalia-o-Redes-de-Computadores-I/assets/84451644/8397c77b-a8df-46ba-90fc-c65a0917407d)

![Captura de tela 2023-12-04 223354](https://github.com/Thilaq/Packet-Tracer---Avalia-o-Redes-de-Computadores-I/assets/84451644/fd01a06a-ca63-43ec-9792-d68c0a4ef26f)

![image](https://github.com/Thilaq/Packet-Tracer---Avalia-o-Redes-de-Computadores-I/assets/84451644/592e0fc0-e235-4663-9e26-f38bb37bb61c)


Configure os computadores. Isso inclui atribuição de um endereço IP a cada computador, configuração da máscara de rede e configuração do gateway.

![image](https://github.com/Thilaq/Packet-Tracer---Avalia-o-Redes-de-Computadores-I/assets/84451644/4138b540-40a9-413e-a220-67321033be84)

Teste de ping:

Ocasionalmente a rede 3 falhou em enviar para a Rede 1, mas na maior parte houve sucesso.

![Captura de tela 2023-12-04 225904](https://github.com/Thilaq/Packet-Tracer---Avalia-o-Redes-de-Computadores-I/assets/84451644/738c738a-9f16-42e8-9bbc-2ccdd0b6efa5)
![Captura de tela 2023-12-04 225917](https://github.com/Thilaq/Packet-Tracer---Avalia-o-Redes-de-Computadores-I/assets/84451644/4ca505bf-fcd3-4cdb-9852-2a6a0d79b3ab)
![Captura de tela 2023-12-04 225842](https://github.com/Thilaq/Packet-Tracer---Avalia-o-Redes-de-Computadores-I/assets/84451644/3465d9bc-9b9f-441c-b7d2-de5eba9a9cd9)

Simulação

![image](https://github.com/Thilaq/Packet-Tracer---Avalia-o-Redes-de-Computadores-I/assets/84451644/da09f196-5262-47e6-9a0f-5955d2f048cb)
![image](https://github.com/Thilaq/Packet-Tracer---Avalia-o-Redes-de-Computadores-I/assets/84451644/9fc550d6-9559-48cc-91d9-7a5c5686474d)
![image](https://github.com/Thilaq/Packet-Tracer---Avalia-o-Redes-de-Computadores-I/assets/84451644/0d06b824-207d-413f-a2e9-bf1f593cda89)
![image](https://github.com/Thilaq/Packet-Tracer---Avalia-o-Redes-de-Computadores-I/assets/84451644/471f7343-e8c2-4030-bb6e-b02016530049)
![image](https://github.com/Thilaq/Packet-Tracer---Avalia-o-Redes-de-Computadores-I/assets/84451644/78e7d7c3-565f-4b18-820f-6fa190c46b14)
![image](https://github.com/Thilaq/Packet-Tracer---Avalia-o-Redes-de-Computadores-I/assets/84451644/411b8177-4c80-4d33-a56f-70ab8d71cbd6)
![image](https://github.com/Thilaq/Packet-Tracer---Avalia-o-Redes-de-Computadores-I/assets/84451644/81571746-95e9-48a1-b5fc-4cfb3ffb069d)
![image](https://github.com/Thilaq/Packet-Tracer---Avalia-o-Redes-de-Computadores-I/assets/84451644/52ef2bdc-7eca-4870-b4d3-8898a07aef15)

O símbolo de foguinho nos pings indica que o pacote de dados foi entregue ao destino, mas o destino não respondeu. Isso pode significar várias coisas, incluindo:

    O destino está desligado.
    O destino está com problemas de conectividade.
    O destino está com problemas de processamento.

O símbolo de x nos pings indica que o pacote de dados foi perdido. Isso pode significar várias coisas, incluindo:

    O pacote de dados foi perdido durante a transmissão.
    O pacote de dados foi descartado pelo roteador ou switch.
    O destino não está recebendo os pacotes de dados.
    Ou algum problema com o próprio Packet Tracer.

Arraste e solte os seguintes dispositivos para o espaço de trabalho:

    1 Roteador.
    1 Switch.
    1 Terminação Serial para cada roteador.
    2 Dispositivos Wireless.
    1 Dispositivo Server.
    20 PCs (por exemplo, PC1 a PC10).
    5 Notebooks (por exemplo, NB1 a NB5).

![image](https://github.com/Thilaq/Packet-Tracer---Avalia-o-Redes-de-Computadores-I/assets/84451644/567c28fd-ee3e-4235-bad4-cc9dd136de6c)

    Conecte os PCs, e o Server aos Switch.

![image](https://github.com/Thilaq/Packet-Tracer---Avalia-o-Redes-de-Computadores-I/assets/84451644/060d7b13-37ae-4ffb-a21c-9fdfb8ee22fa)

    Conecte o Switch ao Roteador.

    Conecte os Roteadores usando os Dispositivos de Terminação Serial.

![image](https://github.com/Thilaq/Packet-Tracer---Avalia-o-Redes-de-Computadores-I/assets/84451644/e289f115-8613-4b54-8961-8a850ce99078)

    Conecte os Dispositivos Wireless aos Switches.

    Configure os endereços IP nos Notebooks Classe B.

![image](https://github.com/Thilaq/Packet-Tracer---Avalia-o-Redes-de-Computadores-I/assets/84451644/d94fe958-3278-449a-a4b2-d367656b272b)

    No Server, configure o serviço DHCP para distribuir endereços IP Classe A para os PCs.

![image](https://github.com/Thilaq/Packet-Tracer---Avalia-o-Redes-de-Computadores-I/assets/84451644/e7076605-b82e-4305-8c7d-d7d9cf0730c9)
![image](https://github.com/Thilaq/Packet-Tracer---Avalia-o-Redes-de-Computadores-I/assets/84451644/c2a5cdd2-e963-471f-bb29-235c577246d5)

    Configure os Dispositivos Wireless
   
![image](https://github.com/Thilaq/Packet-Tracer---Avalia-o-Redes-de-Computadores-I/assets/84451644/d5d29a60-adea-49d2-a777-b3d602d78d91)
![image](https://github.com/Thilaq/Packet-Tracer---Avalia-o-Redes-de-Computadores-I/assets/84451644/aeee7cc9-c478-443b-8321-e32f04c8fc83)

    
simulação
![Captura de tela 2023-12-05 165659](https://github.com/Thilaq/Packet-Tracer---Avalia-o-Redes-de-Computadores-I/assets/84451644/41ad8c8f-eab1-4ccb-8ceb-d056b8ba5664)
![Captura de tela 2023-12-05 165711](https://github.com/Thilaq/Packet-Tracer---Avalia-o-Redes-de-Computadores-I/assets/84451644/c33c22dd-22a6-4bf6-ab89-ef31caf37bf3)

![image](https://github.com/Thilaq/Packet-Tracer---Avalia-o-Redes-de-Computadores-I/assets/84451644/b01fedc6-7365-4be3-bec1-756bebbc720b)
![image](https://github.com/Thilaq/Packet-Tracer---Avalia-o-Redes-de-Computadores-I/assets/84451644/5759e659-3ee6-4ecf-a6ca-67516e2b7fab)
 
![image](https://github.com/Thilaq/Packet-Tracer---Avalia-o-Redes-de-Computadores-I/assets/84451644/222b4e61-2287-4ea6-8561-3af203341663)
![image](https://github.com/Thilaq/Packet-Tracer---Avalia-o-Redes-de-Computadores-I/assets/84451644/b5765e03-7081-49b7-93b1-b39d9f8c3875)

após um tempo começou a ter alguns sucessos nos pings.
