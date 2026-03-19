## 🔄 Workflow

### 📌 Data Processing
- Load dataset (Fashion MNIST)  
- Normalize pixel values  
- Reshape images to match CNN input format  
- Create batches for training  

---

### 🧠 Model Architecture
- Build Generator network (Dense → Reshape → Conv layers)  
- Build Discriminator network (Conv → LeakyReLU → Dropout)  
- Combine Generator and Discriminator into GAN  

---

### ⚙️ Training Pipeline
- Generate random noise as input to Generator  
- Create fake images using Generator  
- Train Discriminator on real and fake images  
- Train Generator to fool Discriminator  
- Alternate training between Generator and Discriminator  
- Train model over multiple epochs  

---

## 🛠️ Core Packages Used

- TensorFlow / Keras  
- NumPy  
- Matplotlib  
