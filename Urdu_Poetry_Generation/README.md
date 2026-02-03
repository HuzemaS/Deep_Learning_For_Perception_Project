# Urdu Poetry Text Generation: Comparative Analysis of Deep Learning Models

A comprehensive implementation comparing RNN, LSTM, and Transformer architectures with different optimization algorithms (Adam, RMSprop, SGD) for Urdu poetry text generation.

## 📋 Project Overview

This project performs a comparative analysis of sequence-to-sequence models and optimization algorithms for generating Urdu poetry. It trains 9 different model-optimizer combinations and evaluates them based on perplexity, accuracy, and training efficiency.

**Models Tested:**
- Simple RNN
- LSTM (Long Short-Term Memory)
- Transformer

**Optimizers Tested:**
- Adam
- RMSprop
- SGD

## 📊 Dataset

- **Source:** [Urdu Poetry Dataset](https://huggingface.co/datasets/ReySajju742/Urdu-Poetry-Dataset) from Hugging Face
- **Total Poems:** 1,323
- **Average Poem Length:** ~132 words
- **Vocabulary Size:** 5,000 tokens
- **Max Sequence Length:** 20 tokens

## 🔧 Setup Instructions

### Prerequisites
- Python 3.8 or higher
- pip (Python package manager)
- GPU support recommended (NVIDIA CUDA 11.8+)

### Installation

1. **Clone or download the project:**
   ```bash
   cd "c:\Users\huzem\Downloads\DL_Project\New folder\Part01"
   ```

2. **Create a virtual environment (recommended):**
   ```bash
   python -m venv venv
   
   # On Windows
   venv\Scripts\activate
   
   # On macOS/Linux
   source venv/bin/activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Verify installation:**
   ```bash
   python -c "import tensorflow as tf; print(tf.__version__)"
   ```

## 🚀 How to Run

### Option 1: Jupyter Notebook (Recommended)
```bash
jupyter notebook RNN_LSTM_TRANSFORMER.ipynb
```
Then click "Run All" or execute cells sequentially.

### Option 2: Command Line
```bash
python -c "%run RNN_LSTM_TRANSFORMER.ipynb"
```

### Option 3: Google Colab
1. Upload the notebook to Google Colab
2. Click "Runtime" → "Change runtime type" → Select GPU
3. Run cells sequentially

## ⏱️ Execution Time

- **Total Training Time:** ~30-40 minutes (with GPU)
- **Per Model Training:** ~3-5 minutes average
- **Text Generation:** ~2-3 minutes for 135 samples

## 📤 Expected Outputs

### CSV Files
- **model_comparison_results.csv** - Complete results table with metrics for all 9 model-optimizer combinations
- **generation_samples.csv** - 135 generated text samples with different temperatures and seeds

### Visualization Files (PNG)
- **perplexity_comparison.png** - Line plot comparing model perplexity across optimizers
- **training_time_comparison.png** - Bar chart of training times for all combinations
- **perplexity_heatmap.png** - Heatmap showing perplexity values (Model vs Optimizer)
- **training_history_all.png** - 3×3 grid showing training curves for all combinations
- **accuracy_comparison.png** - Comparison of test vs validation accuracy

### Console Output
- Dataset statistics and sample poems
- Training progress for each model
- Test metrics (Loss, Accuracy, Perplexity)
- Final summary and key findings

## 📊 Sample Output Format

```
================================================================================
RESULTS: LSTM + SGD
================================================================================
Test Loss: 6.4773
Test Accuracy: 0.0389
Perplexity: 650.18
Training Time: 205.48s (3.42m)

================================================================================
COMPLETE RESULTS TABLE
================================================================================
    Model  Optimizer  Test_Loss  Test_Accuracy  Perplexity  Training_Time
      RNN      Adam      6.0876         0.0649      446.27        151.45
     LSTM      Adam      6.3523         0.0731      573.83         97.75
Transformer    Adam      6.5125         0.0542      673.59        316.78
      ...       ...         ...            ...         ...           ...
```

## 🧠 Model Architectures

### Simple RNN
```
Embedding (128) → SimpleRNN (256) → Dropout (0.2) → SimpleRNN (256) 
→ Dropout (0.2) → Dense (256, ReLU) → Dropout (0.2) → Dense (5000, Softmax)
```

### LSTM
```
Embedding (128) → LSTM (256) → Dropout (0.2) → LSTM (256) 
→ Dropout (0.2) → Dense (256, ReLU) → Dropout (0.2) → Dense (5000, Softmax)
```

### Transformer
```
Embedding (128) + Positional Encoding → [MultiHeadAttention (4 heads) 
→ LayerNorm → FeedForward]×2 → GlobalAveragePooling1D → Dense (512, ReLU) 
→ Dropout (0.2) → Dense (5000, Softmax)
```

## ⚙️ Key Configuration

```python
# Training Configuration
epochs = 25
batch_size = 128
validation_split = 0.1
test_split = 0.1

# Vocabulary
num_words = 5000
max_sequence_length = 20
oov_token = "<OOV>"

# Text Generation
seed_words = ['محبت', 'دل', 'شام', 'یاد', 'خوشی']
temperatures = [0.7, 1.0, 1.3]
generated_words = 15
```

## 🔍 Key Findings Summary

The notebook generates automatic summaries including:
- **Best Model by Perplexity** - Lowest average perplexity
- **Best Model by Accuracy** - Highest test accuracy
- **Fastest Model** - Shortest training time
- **Architecture Comparison** - Average metrics per model type
- **Optimizer Comparison** - Average metrics per optimizer

## 💾 Memory Optimization

The code includes 4 memory optimization fixes:
1. **Line Limiting:** Restricted to 15,000 lines maximum
2. **Vocabulary Limiting:** Capped at 5,000 tokens
3. **Sequence Length:** Limited to 20 tokens
4. **Label Format:** Using sparse categorical crossentropy instead of one-hot encoding

## 🐛 Troubleshooting

| Issue | Solution |
|-------|----------|
| Out of Memory Error | Reduce `batch_size` to 64 or decrease lines to 10,000 |
| CUDA Not Found | Install tensorflow-cpu or ensure CUDA drivers are updated |
| Dataset Download Fails | Check internet connection or manually download from Hugging Face |
| GPU Not Detected | Reinstall tensorflow-gpu with appropriate CUDA version |

## 📁 Project Structure

```
RNN_LSTM_TRANSFORMER/
├── RNN_LSTM_TRANSFORMER.ipynb
├── requirements.txt
├── README.md
├── model_comparison_results.csv (generated)
├── generation_samples.csv (generated)
├── perplexity_comparison.png (generated)
├── training_time_comparison.png (generated)
├── perplexity_heatmap.png (generated)
├── training_history_all.png (generated)
└── accuracy_comparison.png (generated)
```

## 📚 References

- **TensorFlow Documentation:** https://www.tensorflow.org/
- **Hugging Face Datasets:** https://huggingface.co/datasets/
- **Urdu Poetry Dataset:** https://huggingface.co/datasets/ReySajju742/Urdu-Poetry-Dataset

## 📝 License

This project is provided as-is for educational and research purposes.

## ✉️ Contact

For questions or issues, please refer to the inline comments in the notebook code.

---

**Last Updated:** 2024
**Python Version:** 3.8+
**Status:** ✅ Production Ready