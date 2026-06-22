# AI_S3_Security_Combo
AI-powered image moderation on AWS — Amazon Rekognition analyzes S3-stored images for unsafe content, objects, and text, governed by a least-privilege IAM role.

# AI + S3 Security Combo

**Amazon Rekognition · Amazon S3 · AWS IAM · Free Tier**

AI-powered image analysis layered on top of a least-privilege S3 security architecture — the exact pattern real content platforms use to screen user-uploaded media before serving it to end users.

---

## Architecture

|Architecture Diagram|![image link](https://github.com/nikunjdaa-sit/AI_S3_Security_Combo/blob/529b0cb9e842e6a0f2a8c5e0f7346fb4d3760f51/architecture.jpg)

---

## Overview

This project extends a secured S3 storage architecture with Amazon Rekognition to automatically detect unsafe content, objects, and text in uploaded images. Security and AI work together: files land in a protected S3 bucket, an AI service scans them, and access stays governed by least-privilege IAM at every layer.

---

## Services Used

| Service | Purpose | Cost |
|---|---|---|
| Amazon Rekognition | AI image analysis — content moderation, object/scene detection, OCR | 5,000 images/month free (first 12 months) |
| Amazon S3 | Stores the images being analyzed | Free Tier |
| AWS IAM | Least-privilege role: S3 read + Rekognition access only | Always Free |

---

## Tags

`Amazon Rekognition` `Content Moderation` `Computer Vision` `S3 Security` `IAM Role` `Least Privilege` `AI/ML Services` `Object Detection` `OCR` `Cloud Architecture` `AWS Free Tier` `No Code`

## Architecture Layers

### 1. Storage Layer — Amazon S3

Images are uploaded to a private, versioned S3 bucket with Block Public Access enabled. The bucket is reused from the S3 Security Audit project, so it already carries the correct security baseline: versioning on, public access off, server-side encryption default.

### 2. AI Analysis Layer — Amazon Rekognition

Amazon Rekognition analyzes each image for three types of content:

- **Content Moderation** — detects unsafe or inappropriate material (explicit content, violence, alcohol, gambling) and returns each category with a confidence percentage. A result of "No moderation labels detected" means the image is clean — this is a correct, successful result, not a failure.
- **Label Detection** — identifies objects, scenes, and activities with bounding boxes drawn on the image. Returns 5–15 labels per image with confidence scores (e.g. "Person 98.4%", "Outdoors 91.2%").
- **Text Detection (OCR)** — extracts and highlights every visible text string in the image, the same technology that powers license-plate recognition and document digitization pipelines.

### 3. Access Control Layer — AWS IAM

A dedicated IAM role (`Rekognition-S3-Access-Role`) grants exactly two permissions:

| Policy | Scope |
|---|---|
| `AmazonS3ReadOnlyAccess` | Read images from S3 — no write or delete |
| `AmazonRekognitionReadOnlyAccess` | Call Rekognition analysis APIs only |

The role cannot write, delete, or modify anything anywhere. If these credentials were ever compromised, the blast radius is read-only access to S3 and Rekognition calls — nothing destructive. This is the principle of least privilege applied in practice.

The role's trusted entity is set to **AWS Lambda**, because in a production pipeline a Lambda function (triggered automatically when an image lands in S3) would assume this role to perform the analysis. The role was built with that automation pattern in mind, even though the testing in this project was done manually through the Rekognition console.

---

## What Was Tested

| Test | Result |
|---|---|
| Content moderation — safe image (panda photo) | "No moderation labels detected" — correct for clean content |
| Content moderation — own uploaded images | Returned confidence scores specific to each image's content |
| Label detection with bounding boxes | 5–15 detected objects per image with visual overlays |
| Text detection (OCR) | Extracted and highlighted text strings from an image containing visible text |
| IAM role creation | `Rekognition-S3-Access-Role` created with exactly 2 policies — verified in console |
| S3 bucket security | Block Public Access on, versioning enabled, confirmed in Properties tab |

---

## How This Extends to Production

To make this pipeline fully automatic in production:

1. Add an **S3 event notification** that triggers a Lambda function every time a new object is uploaded.
2. Lambda assumes `Rekognition-S3-Access-Role` and calls `DetectModerationLabels` on the new file.
3. If any unsafe label exceeds a set confidence threshold, Lambda moves the file to a quarantine bucket and publishes an **SNS alert** to a moderation team.
4. Clearly safe and clearly unsafe content is handled automatically; borderline results are routed to a human reviewer queue.

This architecture means AI moderation acts as a first-pass filter at scale, with human review reserved for ambiguous cases — the standard pattern used by real content platforms.

---

## Limitations of AI Moderation

AI moderation is probabilistic, not deterministic. Key tradeoffs:

- Confidence thresholds must be tuned carefully — too low and unsafe content slips through, too high and legitimate content is falsely flagged.
- Context that is obvious to a human (satire, medical imagery, fine art) may trigger false positives.
- Real production systems use AI as a filter, not a final judge — human review handles edge cases.

---



##Screenshot
|1| |S3 IMAGE UPLOAD|![image link](https://github.com/nikunjdaa-sit/AI_S3_Security_Combo/blob/529b0cb9e842e6a0f2a8c5e0f7346fb4d3760f51/Screenshot%202026-06-21%20193814.png)
|2| |S3 BUCKET VERSIONING|![IMAGE LINK](https://github.com/nikunjdaa-sit/AI_S3_Security_Combo/blob/529b0cb9e842e6a0f2a8c5e0f7346fb4d3760f51/Screenshot%202026-06-21%20201949.png)
|3| |S3 BUCKET ACCESS BLOCK|![IMAGE LINK](https://github.com/nikunjdaa-sit/AI_S3_Security_Combo/blob/529b0cb9e842e6a0f2a8c5e0f7346fb4d3760f51/Screenshot%202026-06-21%20202011.png)
|4| |IAM ROLES POLICIES|![IMAGE LINK](https://github.com/nikunjdaa-sit/AI_S3_Security_Combo/blob/529b0cb9e842e6a0f2a8c5e0f7346fb4d3760f51/Screenshot%202026-06-21%20201848.png)
|5| |AMAZON REKOGNITION| |1. IMAGE MODERATION|![IMAGE LINK](https://github.com/nikunjdaa-sit/AI_S3_Security_Combo/blob/529b0cb9e842e6a0f2a8c5e0f7346fb4d3760f51/Screenshot%202026-06-21%20200427.png)|2. IMAGE MODERATION|![IMAGE LINK](https://github.com/nikunjdaa-sit/AI_S3_Security_Combo/blob/529b0cb9e842e6a0f2a8c5e0f7346fb4d3760f51/Screenshot%202026-06-21%20200548.png)
|6| |AMAZON REKOGNITION| |1. LABEL DETECTION|![IMAGE LINK](https://github.com/nikunjdaa-sit/AI_S3_Security_Combo/blob/529b0cb9e842e6a0f2a8c5e0f7346fb4d3760f51/Screenshot%202026-06-21%20200751.png)|2. LABEL DETECTION|![IMAGE LINK](https://github.com/nikunjdaa-sit/AI_S3_Security_Combo/blob/529b0cb9e842e6a0f2a8c5e0f7346fb4d3760f51/Screenshot%202026-06-21%20200916.png)
|7| |AMAZON REKOGNITION| |1. TEXT IN IMAGE|![IMAGE LINK](https://github.com/nikunjdaa-sit/AI_S3_Security_Combo/blob/529b0cb9e842e6a0f2a8c5e0f7346fb4d3760f51/Screenshot%202026-06-21%20201007.png)|2. TEXT IN IMAGE|![IMAGE LINK](https://github.com/nikunjdaa-sit/AI_S3_Security_Combo/blob/529b0cb9e842e6a0f2a8c5e0f7346fb4d3760f51/Screenshot%202026-06-21%20201022.png)
