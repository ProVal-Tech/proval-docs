---
id: 'f7cf60a6-9107-4188-9993-41ed9ed243d1'
slug: /f7cf60a6-9107-4188-9993-41ed9ed243d1
title: 'Windows Feature Pack Update Failure Low Drive Space Error'
title_meta: 'Windows Feature Pack Update Failure Low Drive Space Error'
keywords: ['windows', 'feature', 'update', 'drive', 'space', 'error']
description: 'This document provides a detailed guide on categorizing Windows 10 and 11 computers where the Feature Update Install with Tracking script failed due to a Low Drive Space Error. It outlines the necessary criteria and steps for creating a dynamic group to manage these failures effectively.'
tags: ['update', 'windows']
draft: false
unlisted: true
last_update:
  date: 2025-05-09
---

## Summary

This document categorizes Windows 10 and 11 computers where the `Feature Update Install with Tracking` script failed due to a Low Drive Space Error.

## Dependencies

- [CW RMM - Task - Feature Update Install With Tracking](/docs/5244ac77-6926-4902-a183-b4b2aac18e2b)  
- [CW RMM - Custom Field - Feature Update Install Failure](/docs/1c9abaeb-17f0-4a3b-86ee-953b5b713dc3)

## Summary

![Image](../../../static/img/docs/f7cf60a6-9107-4188-9993-41ed9ed243d1/image_1.webp)  
**Group Type:** Dynamic Group  
**Group Name:** Windows Feature Pack Update Failure: Low Drive Space Error  

**Description:**  
Categorize Windows 10 and 11 computers where the `Feature Update Install with Tracking` script failed due to a Low Drive Space Error.

## Criteria

1. Select `OS Build Number` for the criteria, choose `Does Not Contain any` for the comparator, and type `19045` and `22631` in the condition box.  
   ![Image](../../../static/img/docs/f7cf60a6-9107-4188-9993-41ed9ed243d1/image_2.webp)  
   ![Image](../../../static/img/docs/f7cf60a6-9107-4188-9993-41ed9ed243d1/image_3.webp)  
   ![Image](../../../static/img/docs/f7cf60a6-9107-4188-9993-41ed9ed243d1/image_4.webp)  
   ![Image](../../../static/img/docs/f7cf60a6-9107-4188-9993-41ed9ed243d1/image_5.webp)  

2. Click the `Add Criteria` button to add another criterion.  
   ![Image](../../../static/img/docs/f7cf60a6-9107-4188-9993-41ed9ed243d1/image_6.webp)  

3. Select the `Feature Update Install Failure` custom field for criteria, choose `Equal` for the comparator, and type `Low Drive Space Error` in the condition box.  
   ![Image](../../../static/img/docs/f7cf60a6-9107-4188-9993-41ed9ed243d1/image_7.webp)  
   ![Image](../../../static/img/docs/f7cf60a6-9107-4188-9993-41ed9ed243d1/image_8.webp)  

## Group

Click the `Save` button to save the group.  
![Image](../../../static/img/docs/f7cf60a6-9107-4188-9993-41ed9ed243d1/image_9.webp)  
![Image](../../../static/img/docs/f7cf60a6-9107-4188-9993-41ed9ed243d1/image_10.webp)

## Changelog

### 2026-12-07

- Deprecated

### 2025-04-10

- Initial version of the document
