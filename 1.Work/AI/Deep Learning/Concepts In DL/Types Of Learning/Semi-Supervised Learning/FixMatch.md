## 1. Định Nghĩa
FixMatch là một phương pháp [[Semi-Supervised Learning]] kết hợp hai kỹ thuật cốt lõi:
1. **[[Consistency Regularization]]**
2. **[[Pseudo-Labeling - Self-Training]]**
## 2. Cơ Chế Hoạt Động 
Quy trình huấn luyện trong mỗi mini-batch gồm 2 nhánh song song:
### A. Nhánh có nhãn
- Áp dụng train augmentation thông thường (như random flip, crop).
- sử dụng [[Cross-Entropy Loss]]
### B. Nhánh không nhãn
Với mỗi mẫu không nhãn $u_b$:
1. **Tạo 2 phiên bản:**
   - **Weak augmentation:** Crop, flip cơ bản.
   - **Strong augmentation:** Biến đổi mạnh bằng RandAugment
2. **Tạo Pseudo-label:** Đưa biến thể nhẹ qua mô hình để lấy phân phối xác suất, nếu dự đoán có confidence vượt ngưỡng đặt ra thì lấy dự đoán đó làm pseudo-label 
3. **Tính Unsupervised Loss:** ép dự đoán trên bản biến thể mạnh $\mathcal{A}(u_b)$ phải khớp với pseudo-label:
## 3. Tổng Hàm Mất Mát
$$
\mathcal{L} = \mathcal{L}_s + \lambda_u \mathcal{L}_u
$$
- $\mathcal{L}_s$: Supervised Cross-Entropy loss.
- $\mathcal{L}_u$: Unsupervised consistency loss.
- $\lambda_u$: Hệ số cân bằng (thường đặt mặc định $\lambda_u = 1$, rất ít phải tinh chỉnh).

## 4. Code Mẫu 
do số lượng unlabeled data áp đảo so với labeled nên ta sẽ đặt batch size của unlabel_loader nhiều hơn so với labeled_loader
```python
import torch
import torch.nn.functional as F

def train_one_epoch(
    model,
    labeled_loader,
    unlabeled_loader,
    optimizer,
    criterion,
    device,
    threshold=0.95,
    lambda_u=1.0,
):
    model.train()

    total_loss = 0.0
    total_sup_loss = 0.0
    total_unsup_loss = 0.0
    total_mask = 0.0
    num_steps = 0

    unlabeled_iter = iter(unlabeled_loader)

    for x, y in labeled_loader:

        # Get unlabeled batch
        try:
            u_w, u_s = next(unlabeled_iter)
        except StopIteration:
            unlabeled_iter = iter(unlabeled_loader)
            u_w, u_s = next(unlabeled_iter)

        x = x.to(device)
        y = y.to(device)
        u_w = u_w.to(device)
        u_s = u_s.to(device)

        # 1. Supervised loss
        logits_x = model(x)
        loss_sup = criterion(logits_x, y)

        # 2. Generate pseudo-labels using weak augmentation
        with torch.no_grad():
            logits_uw = model(u_w)
            probs = torch.softmax(logits_uw, dim=1)

            confidence, pseudo_labels = probs.max(dim=1)
            mask = (confidence >= threshold).float()

        # 3. Predict strong augmented images
        logits_us = model(u_s)

        # 4. Unsupervised loss
        loss_unsup = (
            criterion(logits_us, pseudo_labels) * mask
        ).mean()

        # 5. Total loss
        loss = loss_sup + lambda_u * loss_unsup

        # 6. Backpropagation
        optimizer.zero_grad()
        loss.backward()
        optimizer.step()

        # Statistics
        total_loss += loss.item()
        total_sup_loss += loss_sup.item()
        total_unsup_loss += loss_unsup.item()
        total_mask += mask.mean().item()
        num_steps += 1

    return {
        "loss": total_loss / num_steps,
        "sup_loss": total_sup_loss / num_steps,
        "unsup_loss": total_unsup_loss / num_steps,
        "mask_ratio": total_mask / num_steps,
    }
```