---
title: "สร้างภาพประกอบด้วย AI และ Stable Diffusion: ขั้นตอนและข้อควรระวังใน Google Colab"
lastmod: "2026-11-23"
slug: "AI(StableDiffusion)を使ってイラスト画像生成する方法"
date: 2023-04-06T00:43:19+09:00
tags: ["AI", "Stable Diffusion", "ภาพประกอบ", "สร้างภาพ", "Google Colaboratory"]
draft: false
image: "img.webp"
categories: ["programming", "image-generation"]
description: "อธิบายวิธีสร้างภาพประกอบด้วย Stable Diffusion และ Google Colab พร้อมข้อควรตรวจสอบก่อนเริ่ม เช่น การจัดสรร GPU และใบอนุญาตของโมเดล"
---

# Stable Diffusion คืออะไร

Stable Diffusion เป็นตระกูลโมเดล latent diffusion ที่สร้างภาพจากข้อความหรือเงื่อนไขอื่น งานวิจัยที่เกี่ยวข้องรวมถึงผลงานของทีม CompVis ซึ่งมีนักวิจัยจากมหาวิทยาลัยมิวนิกเข้าร่วม

# สิ่งที่ต้องเตรียม

- บัญชี Google

เท่านี้ก็เพียงพอสำหรับตัวอย่างนี้

# ขั้นตอนการสร้างภาพ

ขั้นตอนนี้เริ่มจากตัวอย่างที่เขียนไว้ในปี 2023 แล้วปรับให้ตรงกับ Diffusers API ปัจจุบัน GPU ฟรีของ Colab ไม่พร้อมใช้งานตลอดเวลา โควตา ชนิด GPU และเวลาที่ใช้งานได้อาจเปลี่ยนแปลง หากไม่ได้รับการจัดสรร GPU ให้ลองใหม่ภายหลังหรือใช้สภาพแวดล้อมอื่นที่พร้อมใช้งาน

ก่อนโหลดน้ำหนักโมเดล ให้อ่าน model card และใบอนุญาต CreativeML OpenRAIL-M บน Hugging Face ปฏิบัติตามข้อห้ามในการใช้งาน เงื่อนไขการเผยแพร่ และกฎหมายในพื้นที่ของคุณ การใช้ใบอนุญาตนี้ไม่ได้รับรองว่าลิขสิทธิ์หรือความชอบด้วยกฎหมายของภาพที่สร้างจะไม่มีปัญหา

EasyNegative ที่ใช้ในตัวอย่างนี้เป็น embedding แบบ Textual Inversion ซึ่งเผยแพร่แยกต่างหาก ให้โหลด embedding ด้วยโค้ดด้านล่างก่อนนำไปใช้ใน prompt

1. เปิด https://colab.research.google.com
2. เลือก “สร้างโน้ตบุ๊กใหม่” จากเมนู “ไฟล์” ด้านซ้ายบน
3. เลือก “การตั้งค่าโน้ตบุ๊ก” จากเมนู “แก้ไข”
4. เปลี่ยน “ตัวเร่งฮาร์ดแวร์” เป็น GPU
![ภาพหน้าต่างการตั้งค่า Colab](img_2.webp)
5. วางโค้ดต่อไปนี้แล้วเรียกใช้

```
!pip install -U diffusers transformers accelerate
```
6. วางโค้ดต่อไปนี้แล้วเรียกใช้

```
import torch
from diffusers import DiffusionPipeline
from huggingface_hub import hf_hub_download
```
7. วางโค้ดต่อไปนี้แล้วเรียกใช้

```
pipe = DiffusionPipeline.from_pretrained("gsdf/Counterfeit-V2.5", dtype=torch.float16)
easynegative_path = hf_hub_download(repo_id="gsdf/EasyNegative", repo_type="dataset", filename="EasyNegative.safetensors")
pipe.load_textual_inversion(easynegative_path, token="EasyNegative")
pipe.to("cuda")
```
8. วางโค้ดต่อไปนี้แล้วเรียกใช้

```
prompt = "((masterpiece,best quality)),1girl, solo, animal ears, rabbit, barefoot, knees up, dress, sitting, rabbit ears, short sleeves, looking at viewer, grass, short hair, smile, white hair, puffy sleeves, outdoors, puffy short sleeves, bangs, on ground, full body, animal, white dress, sunlight, brown eyes, dappled sunlight, day, depth of field"
n_prompt = "EasyNegative, extra fingers,fewer fingers"

image = pipe(prompt, negative_prompt = n_prompt).images[0]
image
```
Prompt ที่ใช้ในตัวอย่างนี้อ้างอิงจาก Prompt ของ [Counterfeit-V2.5 บน Hugging Face](https://huggingface.co/gsdf/Counterfeit-V2.5)

## ผลลัพธ์ที่สร้างได้ (ตัวอย่างบางส่วน)

![ภาพผลลัพธ์ 1](img_1.webp)

![ภาพผลลัพธ์ 3](img_3.webp)

![ภาพผลลัพธ์ 4](img_4.webp)

## เอกสารอ้างอิง

- [โมเดล Counterfeit-V2.5 บน Hugging Face](https://huggingface.co/gsdf/Counterfeit-V2.5)
- [สร้างโปรแกรมสร้างภาพด้วย AI ใน 15 นาที: การเขียนโปรแกรมพร้อมคำบรรยาย](https://www.youtube.com/watch?v=l8-fVSM2PVQ) (ภาษาญี่ปุ่น)
- [คำถามที่พบบ่อยของ Google Colab: ข้อจำกัดทรัพยากร](https://research.google.com/colaboratory/faq.html)
- [Diffusers: การโหลด pipeline](https://huggingface.co/docs/diffusers/using-diffusers/loading)
- [model card และใบอนุญาต Stable Diffusion](https://huggingface.co/gsdf/Counterfeit-V2.5)
- [CompVis: งานวิจัยและโค้ด Stable Diffusion](https://github.com/CompVis/stable-diffusion)
- [embedding แบบ textual inversion: EasyNegative](https://huggingface.co/datasets/gsdf/EasyNegative)
