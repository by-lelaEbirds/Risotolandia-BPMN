%% Comparativo de Processos: Cenário Atual vs. Propostas de Intervenção
graph TD
    subgraph "Cenário 1: Processo Atual (AS-IS)"
        direction LR
        A_start([Início]) --> A_task_collect("Coletar Dados<br>Externos (Manual)");
        A_task_collect --> A_task_input("Usuários Inserem<br>Dados e Cálculos<br>em Planilha");
        A_task_input --> A_gateway_split{"<br>"};
        A_gateway_split -- "Cálculo A" --> A_report_a("Relatório A");
        A_gateway_split -- "Cálculo B" --> A_report_b("Relatório B");
        A_report_a --> A_task_receive("Gestores Recebem<br>Relatórios Conflitantes");
        A_report_b --> A_task_receive;
        A_task_receive --> A_final_end([Fim]);

        style A_final_end fill:#FF6347,stroke:#333
        style A_gateway_split fill:#FFA500,stroke:#333
    end

    subgraph "Alternativa 1: Intervenção Híbrida com IA de Suporte (TO-BE)"
        direction LR
        B_start([Início]) --> B_task_bot("Bot Coleta<br>Dados Externos");
        B_task_bot --> B_task_input_form("Usuários Inserem<br>Dados em Formulário<br>com Suporte de IA");
        B_task_input_form --> B_db["Banco de Dados<br>Centralizado"];
        B_db --> B_task_bi_calc("BI Aplica<br>Cálculo Único");
        B_task_bi_calc --> B_task_dashboard("Dashboard<br>Unificado");
        B_task_dashboard --> B_final_end([Fim]);

        style B_final_end fill:#90EE90,stroke:#333
        style B_task_input_form fill:#B0E0E6,stroke:#333
    end

    subgraph "Alternativa 2: Central de Governança de Dados (TO-BE)"
        direction LR
        C_start([Início]) --> C_task_collect_all("Dados são<br>Coletados");
        C_task_collect_all --> C_task_validate("Sistema Valida<br>Dados Automaticamente");
        C_task_validate --> C_gateway_approval{"Dados Válidos?"};
        C_gateway_approval -- Sim --> C_task_approve("Data Steward<br>Revisa e Aprova");
        C_gateway_approval -- Não --> C_task_notify("Notificar<br>Origem para<br>Correção");
        C_task_notify --> C_task_collect_all;
        C_task_approve --> C_dw["Data Warehouse<br>(Fonte da Verdade)"];
        C_dw --> C_task_bi_report("Gerar Relatório<br>Certificado");
        C_task_bi_report --> C_final_end([Fim]);

        style C_final_end fill:#90EE90,stroke:#333
        style C_gateway_approval shape:diamond,fill:#FFA500
        style C_task_approve fill:#B0E0E6,stroke:#333
    end
