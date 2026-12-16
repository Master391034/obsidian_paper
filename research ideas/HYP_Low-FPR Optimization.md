---

id: HYP-002  
type: hypothesis  
status: proposed  
created: 2026-12-16  
tags:

- loss-functions
    
- imbalanced-learning
    
- false-positive-rate
    

---

# Low-FPR Optimization

## Исследовательский вопрос

Какая функция потерь позволяет максимизировать Recall детектора вредоносных пакетов при ограниченном False Positive Rate?

## Мотивация

Реальные потоки npm и PyPI характеризуются низкой долей вредоносных пакетов. Даже небольшая частота ложных срабатываний способна привести к значительной нагрузке на систему анализа.

## Кандидаты

- Binary Cross-Entropy
    
- Weighted BCE
    
- Focal Loss
    
- Tversky Loss
    
- BCE + Tversky Loss
    
- Focal Tversky Loss
    
- BCE + differentiable FPR penalty
    

## Основные метрики

- Recall@FPR=0.1%
    
- Recall@FPR=0.01%
    
- Partial ROC-AUC
    
- PR-AUC
    
- False Positives per Million
    
- Calibration Error
    

## Методологические требования

Использовать одинаковую архитектуру, признаки и разбиение данных.

Подбирать пороги исключительно на validation или calibration set.

Проверять достаточность отрицательной выборки для измерения низкого FPR.

Исследовать влияние batch size, состава батчей и ошибочной разметки.

Учитывать, что Gradient Accumulation для нелинейных агрегированных loss не эквивалентен увеличению батча.

## Связанные публикации

- [[Cerebro — Zhang et al. (2025)]]
    
- [[Focal Loss — Lin et al. (2017)]]
    
- [[Tversky Loss — Salehi et al. (2017)]]
    
- [[Focal Loss Calibration — Mukhoti et al. (2020)]]
    
- [[Neyman-Pearson Classification — Tong et al. (2018)]]
    

## Связанные концепции

- [[Loss Functions]]
    
- [[Class Imbalance]]
    
- [[Threshold Tuning]]
    
- [[False Positive Rate]]
    
- [[Probability Calibration]]
    
- [[Dataset Validation Protocol]]