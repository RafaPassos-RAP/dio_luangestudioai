# dio_luangestudioai
No estudo sobre os serviços do Azure, explorei como o Serviço de Bot do Azure permite desenvolver e gerenciar bots de forma eficiente, aproveitando bases de dados já existentes. Por ser uma plataforma em nuvem, oferece integração com o Azure AI Language e outros serviços, além de possibilitar conectividade através de diversos canais.

Um dos pontos importantes foi entender como a compreensão da linguagem coloquial funciona. Por exemplo, ao dizer “acenda a luz”, o serviço identifica a palavra “luz” como entidade, entende a intenção de acender como ação desejada e executa o comando. Para tornar a interação mais natural, é possível utilizar recursos de fala para texto com o serviço Azure Speech, que transcreve áudio em tempo real.

Na prática com o Azure AI Speech, foi possível explorar funcionalidades de transcrição em tempo real, tanto em áudios ao vivo quanto em arquivos de áudio previamente enviados. O serviço transforma fala em texto sem necessidade de escrever código, permitindo observar com facilidade os resultados e abrindo possibilidades para várias aplicações.

Também utilizei o Language Studio, que auxilia na análise semântica de falas e textos, permitindo identificar sentimentos, comportamentos ou tons emocionais. Criamos um recurso de classificação de texto no Azure Cognitive Language para analisar sentimentos em avaliações de clientes, como no caso de um hotel. Os resultados mostraram percentuais claros — por exemplo, 96% negativo e 3% neutro — permitindo compreender de forma prática como a ferramenta avalia a percepção dos usuários.
