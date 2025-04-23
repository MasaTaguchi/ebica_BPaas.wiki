graph TD
    A[1. ユーザーがSlackで質問] --> B(2. Slack Bot/App);
    B --> C{3. 連携ハブ (GAS/サーバー等)};
    C -- 質問を送信 --> D[4. Dify API];

    subgraph 5. Dify処理
        direction LR
        D1[質問受信] --> D2[ナレッジ検索<br>(Confluence/スプレッドシート)]
        D2 --> D3[LLMによる回答生成]
        D3 --> E{回答/回答不能メッセージ生成}
    end

    D --> D1;
    E -- 回答/メッセージを返す --> C;

    subgraph データソース (Difyナレッジ)
        Confluence[Confluenceデータ<br>(エクスポート済)]
        SpreadsheetData[スプレッドシートデータ<br>(エクスポート/API)]
    end
    D2 --- Confluence;
    D2 --- SpreadsheetData;


    C -- 応答を処理 --> F{6. 回答が見つかったか?};
    F -- Yes --> G[7a. 連携ハブ: 回答をSlack Botへ送信];
    G --> H[8a. Slack Bot: ユーザーに回答を送信];
    G --> I[7b. 連携ハブ: Q&Aを<br>スプレッドシートに記録];

    F -- No --> J[7c. 連携ハブ: 回答不能通知を<br>別Slackチャンネルへ送信];

    subgraph 記録/通知先
        SheetLog[QA記録用スプレッドシート]
        SlackNotify[通知用Slackチャンネル]
    end

    I ---> SheetLog;
    J ---> SlackNotify;

    %% スタイル調整
    style A fill:#f9f,stroke:#333,stroke-width:2px
    style H fill:#ccf,stroke:#333,stroke-width:2px
    style SheetLog fill:#cfc,stroke:#333,stroke-width:1px,color:#000
    style SlackNotify fill:#fcc,stroke:#333,stroke-width:1px,color:#000
    style Confluence fill:#eee,stroke:#333,stroke-width:1px,color:#000
    style SpreadsheetData fill:#eee,stroke:#333,stroke-width:1px,color:#000
