# DETR demo (ЛР 6, Методи машинного навчання)

Запуск демо зі статті N. Carion et al. "End-to-End Object Detection with Transformers" (ECCV 2020),
https://arxiv.org/abs/2005.12872, офіційний код - https://github.com/facebookresearch/detr

Грабченко Олександр, Стогнійчук Інна, ФБ-33.

## Що тут

- `detr_demo.ipynb` - ноутбук: завантаження DETR-R50 з готовими вагами, детекція на трьох зображеннях COCO val2017,
  аналіз 100 object queries і порогу впевненості, карти уваги декодера.
- `images/` - використані зображення з COCO val2017.

## Як запустити

```
git clone https://github.com/facebookresearch/detr.git
pip install torch torchvision matplotlib pillow scipy
jupyter lab detr_demo.ipynb
```

Тека `detr` має лежати поряд з ноутбуком (модель береться через `torch.hub.load('detr', ..., source='local')`).
На Windows з conda може знадобитись `KMP_DUPLICATE_LIB_OK=TRUE` (вже прописано в першій клітинці).
