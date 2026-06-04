DE TAI: PHAN LOAI DO DUNG HOC TAP TREN BAN (TINYML)
Mon hoc: Mang cam bien

Sinh vien thuc hien: Tran Phuong Thao

Ma sinh vien: N23DCCI067

Lop: D23CQCI01-N

1. Mo ta de tai
Du an ung dung cong nghe TinyML (Edge AI) de nhan dien va phan loai 4 loai do dung hoc tap pho bien qua hinh anh thoi gian thuc:

But (Pen)

Sach (Book)

Thuoc ke (Ruler)

May tinh cam tay (Calculator)

Mo hinh duoc huan luyen tren nen tang Edge Impulse, toi uu hoa de chay tren cac thiet bi nhung co tai nguyen han che.

2. Mo ta cau truc thu muc
Dua tren ma nguon thuc te, repository bao gom cac thanh phan sau:

edge-impulse-sdk/: Thu vien loi chua toan bo ma nguon de chay AI va xu ly tin hieu.

classifier/: Bo phan loai, chiu trach nhiem thuc thi logic suy luan AI.

tensorflow/: Thu vien TensorFlow Lite cho vi dieu khien.

dsp/: Cac thuat toan xu ly tin hieu so de trich xuat dac trung anh.

CMSIS/: Thu vien toi uu hoa cho kien truc ARM.

model-parameters/: Chua tham so dac trung cua mo hinh (nhan phan loai, thong so dau vao).

model_metadata.h: Thong tin phien ban va cau hinh cam bien.

model_variables.h: Khai bao bien va mang no-ron.

tflite-model/: Chua ma nguon mo hinh TensorFlow Lite da duoc bien dich.

tflite_learn_...compiled.cpp: Ma nguon mo hinh da toi uu.

CMakeLists.txt: Tep tin cau hinh de bien dich du an.

.gitignore: Dung de loai bo cac file rac hoac file tam, dam bao repository luon sach.

3. Cac phu thuoc (Dependencies)
He thong yeu cau cac cong cu sau de bien dich va thuc thi:

Ngon ngu: C++11 tro len.

Trinh bien dich: GCC / G++ hoac Clang.

Cong cu build: CMake (phien ban 3.0 tro len).

Thu vien: Tat ca phu thuoc da duoc dong goi san trong edge-impulse-sdk.

4. Huong dan cai dat va chay
Buoc 1: Tai ma nguon
Bash
git clone https://github.com/Phuongthao1025/mangcambien-cuoiky-TranPhuongThao.git
cd mangcambien-cuoiky-TranPhuongThao
Buoc 2: Tich hop vao ung dung
Include cac thu muc edge-impulse-sdk, model-parameters va tflite-model vao du an C++ cua ban.

Goi ham run_classifier() de bat dau nhan dien hinh anh tu camera.

Buoc 3: Bien dich bang CMake
Bash
mkdir build
cd build
cmake ..
make
