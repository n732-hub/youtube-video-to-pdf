# youtube-video-to-pdf
[yt_to_pdf.py](https://github.com/user-attachments/files/35475549/yt_to_pdf.py)


import os
import cv2
import img2pdf
import yt_dlp
import numpy as np

def download_video(url, output_path="temp_video.mp4"):
    print("1/3 Downloading video from YouTube...")
    ydl_opts = {
        'format': 'bestvideo[ext=mp4][height<=720]/best[ext=mp4][height<=720]',
        'outtmpl': output_path,
        'quiet': True
    }
    with yt_dlp.YoutubeDL(ydl_opts) as ydl:
        ydl.download([url])
    return output_path

def extract_unique_frames(video_path, output_folder="frames", diff_threshold=5.0):
    print("2/3 Scanning video for slide changes...")
    os.makedirs(output_folder, exist_ok=True)
    cap = cv2.VideoCapture(video_path)
    fps = int(cap.get(cv2.CAP_PROP_FPS)) or 30
    
    prev_gray = None
    saved_images = []
    frame_count = 0

    while True:
        ret, frame = cap.read()
        if not ret:
            break
            
        # Check 1 frame every 2 seconds
        if frame_count % (fps * 2) == 0:
            gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)
            small_gray = cv2.resize(gray, (320, 180))
            
            if prev_gray is None:
                img_path = os.path.join(output_folder, f"slide_{len(saved_images):04d}.jpg")
                cv2.imwrite(img_path, frame)
                saved_images.append(img_path)
                prev_gray = small_gray
            else:
                diff = np.mean(cv2.absdiff(prev_gray, small_gray))
                if diff > diff_threshold:
                    img_path = os.path.join(output_folder, f"slide_{len(saved_images):04d}.jpg")
                    cv2.imwrite(img_path, frame)
                    saved_images.append(img_path)
                    prev_gray = small_gray
                    
        frame_count += 1

    cap.release()
    print(f"    Captured {len(saved_images)} unique slides.")
    return saved_images

def create_pdf(image_paths, pdf_name="output_slides.pdf"):
    print("3/3 Building your PDF...")
    with open(pdf_name, "wb") as f:
        f.write(img2pdf.convert(image_paths))
    print(f"Done! Saved as {pdf_name}")

if __name__ == "__main__":
    yt_link = input("Paste the YouTube video link and press Enter: ").strip()
    video_file = download_video(yt_link)
    images = extract_unique_frames(video_file)
    if images:
        create_pdf(images)
    if os.path.exists(video_file):
        os.remove(video_file)
