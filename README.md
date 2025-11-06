# Text Summarizer

An intelligent text summarization tool powered by the T5 (Text-to-Text Transfer Transformer) model from Hugging Face. This project can generate clear, concise summaries from long texts or PDF documents.

## Features

- **Direct Text Summarization**: Summarize any text input directly through a simple prompt
- **PDF Document Support**: Extract and summarize text from PDF files
- **Advanced AI Model**: Uses the pre-trained T5-base model (220M parameters) for high-quality summaries
- **Smart Text Processing**: Automatically cleans and preprocesses text for optimal results
- **Customizable Output**: Control summary length, quality, and style through model parameters

## Requirements

- Python 3.7+
- PyTorch
- Transformers (Hugging Face)
- PyPDF2
- Google Colab (optional, but recommended)

## Installation

### For Google Colab

1. Open the notebook in Google Colab
2. Install PyPDF2:
```python
!pip install -q -U PyPDF2
```

The `transformers` library is pre-installed in Colab.

### For Local Setup

```bash
pip install transformers torch PyPDF2
```

## Usage

### 1. Initialize the Model

The notebook automatically loads the T5-base model and tokenizer:

```python
from transformers import T5ForConditionalGeneration, T5Tokenizer

model_name = "t5-base"
tokenizer = T5Tokenizer.from_pretrained(model_name)
model = T5ForConditionalGeneration.from_pretrained(model_name)
```

### 2. Summarize Text Input

```python
text = get_prompt()
summarize_text(text)
```

This will prompt you to enter text and generate a summary.

### 3. Summarize PDF Documents

```python
from google.colab import files
uploaded = files.upload()

if uploaded:
    filename = next(iter(uploaded))
    content = read_pdf(filename)
    summarize_text(content)
```

This will open a file upload dialog where you can select a PDF file to summarize.

## How It Works

### Model Architecture

The project uses **T5-base**, a Text-to-Text Transfer Transformer model that:
- Contains ~220 million parameters
- Handles text up to 512 tokens
- Treats all NLP tasks as text-to-text problems

### Generation Parameters

The summarization uses optimized parameters for quality output:

- **max_length**: 250 tokens (prevents overly long summaries)
- **min_length**: 50 tokens (ensures meaningful summaries)
- **length_penalty**: 2.0 (discourages repetition)
- **num_beams**: 4 (beam search for better quality)
- **early_stopping**: True (stops when complete sentences are formed)

### Text Processing Pipeline

1. **Input**: Raw text or PDF document
2. **Extraction**: PDF text extraction with PyPDF2
3. **Cleaning**: Whitespace normalization using regex
4. **Tokenization**: Convert text to model-readable format
5. **Generation**: AI-powered summary creation
6. **Decoding**: Convert model output back to readable text

## Project Structure

```
Text_Summarizer/
├── Text_summarizer.ipynb    # Main Jupyter notebook
└── README.md                 # Project documentation
```

## Key Functions

### `read_pdf(file_path)`
Extracts and cleans text from PDF files.

### `get_prompt()`
Gets text input from the user via console prompt.

### `summarize_text(prompt)`
Generates a summary using the T5 model with advanced prompt engineering.

## Examples

### Input
```
To extract the top 10 websites on the internet for any particular topic, such as sports, 
you can use a combination of specialized tools and SEO platforms that categorize and rank 
sites by topics, popularity, or SEO metrics...
```

### Output
```
to extract the top 10 websites on the internet for a particular topic, use specialized tools. 
use specialized tools and SEO platforms that categorize and rank sites by topic. use tools 
such as SEMrush, Ahrefs, or DataForSEO Labs.
```

## Limitations

- Maximum input length: 512 tokens (longer texts are automatically truncated)
- PDF files must contain extractable text (scanned images won't work)
- Requires GPU for faster processing (CPU works but is slower)
- Summary quality depends on input text clarity and structure

## Technical Details

- **Model**: T5-base (Text-to-Text Transfer Transformer)
- **Model Size**: ~220M parameters
- **Framework**: PyTorch + Hugging Face Transformers
- **PDF Processing**: PyPDF2
- **Text Cleaning**: Regular Expressions (re module)

## Performance Notes

- First run will download the model (~892MB)
- Subsequent runs use cached model files
- Processing time varies with input length
- GPU acceleration recommended for larger documents

## Troubleshooting

**Issue**: Model download fails
- **Solution**: Check internet connection and Hugging Face Hub availability

**Issue**: PDF text extraction returns empty
- **Solution**: Ensure PDF contains text (not just images)

**Issue**: Summary is too short or generic
- **Solution**: Adjust `min_length` and `max_length` parameters in `summarize_text()`

## Future Enhancements

- Support for multiple PDF files in batch
- Custom summary length selection
- Support for other document formats (DOCX, TXT)
- Fine-tuning on domain-specific content
- Web interface for easier interaction

## Credits

- **Model**: T5 by Google Research
- **Framework**: Hugging Face Transformers
- **PDF Processing**: PyPDF2 library

## License

This project is open source and available for educational and research purposes.

## Contributing

Contributions, issues, and feature requests are welcome!

---

**Note**: This notebook is optimized for Google Colab but can be adapted for local Jupyter environments.

