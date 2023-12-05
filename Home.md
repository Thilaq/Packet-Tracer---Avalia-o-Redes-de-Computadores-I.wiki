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


