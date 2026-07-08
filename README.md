# Romance Scam Checker

Check a photo before you fall for a scam — built on the [FaceSeek Face Search API](https://www.faceseek.online/api-docs).

> Runs a reverse face search on a dating photo and highlights when the face is tied to multiple names or stock/modeling sites — the hallmark of a romance scammer.

## How it works

This example sends a photo to the FaceSeek reverse face search API, which looks
for the **same face** across the public web (not just an identical image file)
and returns the matching source URLs with a similarity score.

## Quick start

```bash
git clone https://github.com/faceseek-online/romance-scam-checker.git
cd romance-scam-checker
pip install -r requirements.txt
export FACESEEK_API_KEY="fsk_your_key"
python main.py path/to/photo.jpg
```

Get a **free API key** at [www.faceseek.online](https://www.faceseek.online) — free daily searches are included.

## Learn more

- 📖 Guide: [Romance Scam Warning Signs](https://www.faceseek.online/blog/romance-scam-warning-signs)
- 📚 API docs: https://www.faceseek.online/api-docs
- 🌐 FaceSeek: https://www.faceseek.online

## License

MIT
