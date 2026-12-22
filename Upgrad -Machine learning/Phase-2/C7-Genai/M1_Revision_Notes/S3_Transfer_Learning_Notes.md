# S3 – Transfer Learning (Revision Notes)

Notebook: M1S3_Transfer_Learning_Notebook.ipynb. Task: classify **5 types of flowers** (Kaggle "flowers-recognition" dataset) by reusing an **ImageNet-pre-trained ResNet50** (TensorFlow/Keras).

Legend: **[NB]** = taught in the notebook. **[Extra]** = my added background or observation, not stated in the notebook.

---

## 1. Concept
**Transfer learning** = reuse a model trained on a large dataset (here **ImageNet**) as the starting point for a new, smaller task.
- Early layers learn **generic low-level features** (edges, colours, textures) that are useful for almost any image task.
- Deeper layers learn **task-specific, high-level features**.
- So we keep the learned feature extractor and only (re)train the part that is specific to our task.

**Why it helps**: less data needed, faster training, usually higher accuracy than training from scratch.

### Two strategies (both used in this notebook, in sequence)
| Strategy | What is trained | When |
|---|---|---|
| **Feature extraction** | Only the new head; base frozen | First, and for small/similar datasets |
| **Fine-tuning** | Head + the **top layers** of the base, at a **low learning rate** | After the head has converged, to adapt features further |

## 2. Data preparation
1. Download via `kagglehub.dataset_download("alxmamaev/flowers-recognition")`. Images are in a `flowers/` sub-folder, one folder per class.
2. `split_dataset_into_test_and_train_sets()` copies files into `data/Train/<class>` and `data/Test/<class>` with an **80/20 split per class**:
   - Shuffle with `np.random.permutation`, take the first 80% for train and the last 20% for test.
   - Splitting **per class** keeps class proportions the same in both sets (stratified).
3. `keras.utils.image_dataset_from_directory(dir, label_mode="categorical", image_size=(224,224), batch_size=64, shuffle=...)`
   - Folder names become class labels. `categorical` = **one-hot** labels.
   - `224x224` is ResNet50's standard input size.
   - Train: `shuffle=True`. Validation: `shuffle=False`.

### Augmentation and preprocessing (`tf.data` pipeline)
- Augmentation on **training data only**: `RandomFlip("horizontal")`, `RandomRotation(0.05)`, `RandomZoom(0.1)`. This increases effective data variety and reduces overfitting. Validation data must stay unaugmented so metrics are comparable.
- `preprocess_input` (from `keras.applications.resnet50`) applies the **exact normalisation ResNet50 was trained with**. Skipping it hurts accuracy. **[Extra]** For ResNet50 this is Caffe-style: RGB to BGR plus subtracting the ImageNet channel means.
- `.map(..., num_parallel_calls=AUTOTUNE).prefetch(AUTOTUNE)` makes loading parallel and overlaps data prep with training, so it is faster.

## 3. Model architecture
```python
base_model = ResNet50(weights='imagenet', include_top=False)
for layer in base_model.layers: layer.trainable = False      # freeze

x = GlobalAveragePooling2D()(base_model.output)
x = Dense(512, activation='relu')(x)
x = Dense(num_classes, activation='softmax', name='fcnew')(x)   # num_classes = 5
model = Model(inputs=base_model.input, outputs=x)
```
| Piece | Why |
|---|---|
| `weights='imagenet'` | Start from pre-learned weights |
| `include_top=False` | Drop ResNet's original 1000-class classifier so we can attach our own head |
| Freeze base layers | Keep the learned features intact; train only the new head first |
| `GlobalAveragePooling2D` | Collapses each feature map to one number (flatten without huge parameter counts) |
| `Dense(512, relu)` | New fully connected layer to learn flower-specific combinations |
| `Dense(5, softmax)` | One probability per flower class, summing to 1 |

Compile (phase 1): `loss='categorical_crossentropy'` (matches one-hot labels), `optimizer='sgd'`, `metrics=['accuracy']`.

**ResNet background [Extra]**: ResNet uses **skip (residual) connections** that let gradients flow through very deep networks, which is why ResNet50 can be 50 layers deep and still train well.

## 4. Training in two phases
**Phase 1: train the head (5 epochs)**
- Base frozen, only the new Dense layers learn. Fast, and it avoids wrecking the pre-trained weights with large random gradients from an untrained head.

**Phase 2: fine-tune (10 epochs)**
```python
split_at = 140
for layer in model.layers[:split_at]: layer.trainable = False   # keep early layers frozen
for layer in model.layers[split_at:]: layer.trainable = True    # unfreeze later layers

sgd = optimizers.SGD(learning_rate=0.001, momentum=0.9, nesterov=True)
model.compile(loss='categorical_crossentropy', optimizer=sgd, metrics=['accuracy'])
model.fit(train_ds, validation_data=val_ds, epochs=10)
```
Rules of thumb stated in the notebook:
- **Do not fine-tune the early layers**: ResNet is already good at low-level features (edges, textures) that transfer well.
- Use a **much lower learning rate** when fine-tuning (typically 10x to 1000x lower than normal) so the pre-trained weights are nudged rather than destroyed. SGD with `momentum=0.9` and `nesterov=True` is used here.
- **You must re-`compile()` after changing `trainable`**, otherwise the change doesn't take effect.

## 5. Inference on a new image
```python
img = keras.utils.load_img(path, target_size=(224,224))
arr = np.expand_dims(keras.utils.img_to_array(img), axis=0)   # add batch dimension
arr = preprocess_input(arr)                                    # same preprocessing as training
pred = model.predict(arr)
class_names[np.argmax(pred)], np.max(pred)                     # label and confidence
```
- `expand_dims` is needed because models expect a **batch** `(1, 224, 224, 3)`.
- `class_names = sorted(os.listdir(testing_dir))`. This matches Keras's alphabetical class ordering from `image_dataset_from_directory`, so the argmax index maps to the right name.
- The notebook reports the fine-tuned model predicts the sample flower correctly.

## 6. When to use which approach [Extra: general guidance]
| Your data | Similar to ImageNet | Very different from ImageNet |
|---|---|---|
| **Small** | Feature extraction (frozen base) | Feature extraction from earlier layers, with heavy augmentation |
| **Large** | Fine-tune top layers | Fine-tune more layers, or train from scratch |

## 7. Observations on this notebook [Extra]
- The "test" folder is also used as the **validation** set during training; there is no separate hold-out test set, so reported accuracy is a bit optimistic for real-world use.
- `data/sample_flower.jpg` (used in the last cell) is not in the S3 folder here, so that cell needs your own flower image to run.
- With `include_top=False` and no `input_shape`, Keras accepts any input size, but the data pipeline fixes it at 224x224.

## Quick revision
- Transfer learning = reuse pre-trained features, retrain only what's task-specific.
- Recipe: frozen base -> new head (GAP + Dense + softmax) -> train head -> unfreeze top layers -> **low LR** fine-tune.
- Always use the base model's own `preprocess_input`.
- Augment train only. Recompile after changing `trainable`.
- Loss: `categorical_crossentropy` for one-hot multi-class labels.

## Self-test questions
1. Why do we set `include_top=False`?
2. Why freeze the base first, then unfreeze later layers?
3. Why use a lower learning rate when fine-tuning?
4. Why are only the later layers (after layer 140) unfrozen?
5. Why apply augmentation only to the training set?
6. What does `GlobalAveragePooling2D` do and why use it instead of `Flatten`?
7. Why must you call `compile()` again after changing `layer.trainable`?
8. Why `np.expand_dims` before `model.predict`?
