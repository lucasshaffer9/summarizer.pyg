# summarizer.pyg
Summarizer
text = input("Paste your text here: ")

sentences = text.split(". ")

# Take first 2 sentences
summary = ". ".join(sentences[:2])

print("\nSummary:")
print(summary)
python summarizer.py
