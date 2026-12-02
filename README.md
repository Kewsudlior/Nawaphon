# 🔐 Confusion

International Computer Security Day — Nawaphon Panprasertsang

---

### 1. Keyword

- Confusion

### 2. Definition

- **Training Camp:** Confusion is provided by mixing or changing the key values used during repeated rounds of encryption. Modifying the key for each round adds complexity, making it more difficult for attackers to analyze the encryption process.
- **Claude Shannon:** Confusion is a cryptographic property that makes the relationship between the encryption key and ciphertext as complex as possible, preventing attackers from easily identifying the key through analysis.

### 3. AI-Generated Translations

- **ChatGPT (OpenAI):** Confusion คือ หลักการรักษาความปลอดภัยในการเข้ารหัสข้อมูลที่ทำให้ความสัมพันธ์ระหว่างกุญแจเข้ารหัส (Encryption Key) กับข้อมูลที่ถูกเข้ารหัส (Ciphertext) มีความซับซ้อนมากที่สุด โดยอาศัยการแทนที่ค่าข้อมูล (Substitution) และการนำ Key ที่แตกต่างกันมาใช้ในแต่ละรอบของการเข้ารหัส เพื่อป้องกันไม่ให้ผู้โจมตีสามารถวิเคราะห์หรือคาดเดากุญแจเข้ารหัสได้ง่าย
- **Gemini (Google):** Confusion คือ คุณสมบัติด้านความปลอดภัยของการเข้ารหัสข้อมูลที่ทำให้ความสัมพันธ์ระหว่างกุญแจเข้ารหัสกับข้อมูลที่ถูกเข้ารหัสมีความซับซ้อนและคาดเดาได้ยาก โดยใช้กระบวนการเปลี่ยนแปลงหรือแทนที่ข้อมูลในแต่ละรอบของการเข้ารหัส ทำให้ผู้โจมตีไม่สามารถค้นหากุญแจหรือถอดรหัสข้อมูลได้อย่างง่ายดาย

### 4. ตัวอย่าง

### Encrypting Data Using Multiple Rounds

บริษัทแห่งหนึ่งต้องการเข้ารหัสข้อมูลสำคัญของลูกค้า เช่น รหัสผ่านและข้อมูลทางการเงิน จึงเลือกใช้อัลกอริทึม AES (Advanced Encryption Standard) ในการเข้ารหัสข้อมูล

ในกระบวนการเข้ารหัส AES จะมีการทำงานหลายรอบ (Rounds) โดยแต่ละรอบจะมีการนำข้อมูลไปผ่านกระบวนการแทนค่าด้วย S-Box (SubBytes) และผสมข้อมูลกับกุญแจย่อย (Round Key) ที่ได้จากกุญแจหลัก (Original Key) ผ่านกระบวนการ AddRoundKey

การทำงานดังกล่าวทำให้ความสัมพันธ์ระหว่างกุญแจเข้ารหัสกับข้อมูลที่ถูกเข้ารหัสมีความซับซ้อนมากขึ้น ส่งผลให้ผู้โจมตีไม่สามารถคาดเดากุญแจหรือวิเคราะห์รูปแบบของข้อมูลที่เข้ารหัสได้ง่าย ซึ่งเป็นการนำหลักการ Confusion มาใช้ในการเพิ่มความปลอดภัยของข้อมูล

---

### References

- [Training Camp – What is Confusion?](https://trainingcamp.com/glossary/confusion/)
- [Claude Shannon – Diffusion and Confusion](https://www.nku.edu/~christensen/diffusionandconfusion.pdf)
- [NIST – Advanced Encryption Standard (AES), FIPS 197](https://csrc.nist.gov/pubs/fips/197/final)
- [Handbook of Applied Cryptography – Confusion and Diffusion](https://citeseerx.ist.psu.edu/document?doi=c7063a8b13c9bf64a92747065f60e427e0172f49&repid=rep1&type=pdf)
