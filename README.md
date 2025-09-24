%% Comparativo de Propostas de Intervenção para Otimização de Processos
graph TD
    subgraph "Proposta 1 (Solução Básica): Padronização de Processo e Treinamento"
        direction LR
        A_start([Início]) --> A_task_analyst_collect("Analista de TI Coleta<br>Dados Externos");
        A_task_analyst_collect --> A_task_analyst_calc("Analista de TI Aplica<br>Cálculo Único Padrão<br>em Planilha Master");
        A_task_analyst_calc --> A_task_analyst_report("Analista Gera<br>Relatório Unificado");
        A_task_analyst_report --> A_final_end([Fim: Relatório Enviado]);

        style A_final_end fill:#90EE90,stroke:#333
    end

    subgraph "Proposta 2 (Solução Intermediária): Centralização com Templates de Planilha"
        direction LR
        B_start([Início]) --> B_task_it_provides("TI Fornece Template<br>de Planilha Protegido");
        B_task_it_provides --> B_task_users_fill("Usuários Preenchem<br>Apenas Campos Editáveis<br>no Template");
        B_task_users_fill --> B_task_it_consolidates("TI Consolida Dados<br>dos Templates Recebidos");
        B_task_it_consolidates --> B_task_it_reports("TI Gera Relatório<br>Consolidado");
        B_task_it_reports --> B_final_end([Fim: Relatório Enviado]);
        
        style B_final_end fill:#90EE90,stroke:#333
    end

    subgraph "Proposta 3 (Avançada e Recomendada): Plataforma Híbrida com IA"
        direction LR
        C_start([Início]) --> C_task_bot("Bot Coleta<br>Dados Externos");
        C_task_bot --> C_task_input_form("Usuários Inserem<br>Dados em Formulário<br>com Suporte de IA");
        C_task_input_form --> C_db["Banco de Dados<br>Centralizado"];
        C_db --> C_task_bi_calc("BI Aplica<br>Cálculo Único");
        C_task_bi_calc --> C_task_dashboard("Dashboard<br>Unificado e Automático");
        C_task_dashboard --> C_final_end([Fim: Análise em Tempo Real]);

        style C_final_end fill:#90EE90,stroke:#333
        style C_task_input_form fill:#B0E0E6,stroke:#333
    end
