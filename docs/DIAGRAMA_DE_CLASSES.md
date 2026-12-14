# Diagrama de Classes

O diagrama apresenta as principais classes implementadas no projeto,
suas responsabilidades e as dependências entre elas.

As classes e relações foram identificadas a partir do código-fonte
do controlador e do supervisório.



classDiagram
direction TB

namespace Controlador_CPP {
    class Aquisicao {
        -validar(dados, erro) bool
        +carregar(caminho, dados, erro) bool
    }

    class Estado {
        +sessao : string
        +ciclo : int
        +ultimo_confirmado : int
        +tem_pendente : bool
        +id_pendente : int
        +bomba_pendente : double
        +aquecedor_pendente : double
        +mesmo_ciclo(nova_sessao, novo_ciclo) bool
        +atualizar_ciclo(nova_sessao, novo_ciclo) void
        +confirmar_comando(novo_id) void
        +preparar_comando(novo_id, bomba, aquecedor) void
        +limpar_pendente() void
        +carregar(caminho) bool
        +salvar(caminho) bool
    }

    class Alarmes {
        +avaliar(nivel_disponivel, nivel, temperatura_disponivel, temperatura) json
    }

    class PoliticaControle {
        +calcular(nivel, temperatura, bomba_atual, aquecedor_atual, resultado) bool
    }

    class ComandoAtuadores {
        <<struct>>
        +bomba : double
        +aquecedor : double
    }

    class MainCpp {
        <<modulo: main.cpp>>
        +main()
        +gravar_json()
    }
}

namespace Supervisao_Python {
    class RepositorioTelemetria {
        -caminho : Path
        +__init__(caminho)
        +carregar() dict
    }

    class App {
        <<modulo: app.py>>
        +main()
    }
}

MainCpp ..> Aquisicao : utiliza
MainCpp ..> Estado : utiliza
MainCpp ..> Alarmes : utiliza
MainCpp ..> PoliticaControle : utiliza
PoliticaControle ..> ComandoAtuadores : preenche resultado
App ..> RepositorioTelemetria : utiliza

