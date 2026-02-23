# Alert System Architecture

The Alert System provides immediate, actionable notifications when high-severity accidents are predicted, utilizing a non-interactive Telegram bot.

## Architecture Diagram

```mermaid
graph TB
    A[Prediction Result] --> B[Alert Controller]
    B --> C{Should Send Alert?}
    
    subgraph Threshold_Logic [Evaluation]
        C -- Yes --> D1[Predicted: Fatal]
        C -- Yes --> D2[Confidence > Threshold]
    end
    
    C -- No --> E[Log & Silently Proceed]
    
    subgraph Messaging_Engine [Telegram Integration]
        D1 & D2 --> F[format_alert_message]
        F --> G[Generate Markdown Payload]
        G --> H[Telegram Bot API POST]
    end
    
    H --> I[End User Notification]
```

## System Logic

### Decision Thresholds
The system follows a safety-first approach. An alert is triggered if:
1. The model predicts a **Fatal** (Class 2) severity.
2. The probability of a Fatal outcome exceeds the `fatal_probability_threshold` (default: 0.8) even if it isn't the primary prediction.

### Alert Payload
The Telegram message is formatted with:
- **Severity Emoji**: 🔴 for Fatal, 🟠 for Serious, 🟢 for Minor.
- **Probability Breakdown**: Confidence scores for all three classes.
- **Google Maps Link**: Deep link using incident coordinates.
- **Safety Recommendations**: Context-aware advice based on predicted severity.

## Telegram Configuration
Requires `telegram_bot_token` and `telegram_chat_id` configured in the system's global YAML settings.
