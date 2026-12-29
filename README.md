# Fog Vision

A single web page that uses your camera and a real-time WebGL filter to make a foggy or dark road easier to see. Video is processed on your device and is not uploaded.

**Safety:** for a passenger or a dashboard-mounted device. The driver should not hold or watch the screen.

## Run

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Open http://localhost:8000 for the landing page; the camera app is `app.html`. Camera access needs `localhost` or HTTPS.

## Use

- Pick a camera (built-in or external), then **Start camera**, or test with a photo.
- Choose a mode, use **Compare** to see the original beside the result, and **Tune** to adjust.

## License

MIT, see [LICENSE](LICENSE). The landing page images and video have their own licence: see [assets/CREDITS.md](assets/CREDITS.md). Based on Fog Vision by Narendra Sisodiya; the licence requires keeping that copyright notice.
