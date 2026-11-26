# Japanese Universities — Difficulty Rank Prediction 🎓

مشروع تعلم آلة (Machine Learning) للتنبؤ بمستوى صعوبة القبول (Difficulty Rank) للجامعات اليابانية اعتمادًا على بياناتها، مع تجربة ومقارنة عدة خوارزميات تصنيف مختلفة.

## نظرة عامة

- **Dataset**: بيانات جامعات يابانية (`japanese_universities.csv`) تتضمن: نوع الجامعة، الموقع الجغرافي، سنة التأسيس، عدد الكليات والأقسام، وجود دراسات عليا أو تعليم عن بعد، تقييمات الطلاب، وغيرها.
- **الهدف (Target)**: `difficulty_rank` — تصنيف ترتيبي (Ordinal) لمستوى صعوبة الجامعة بدرجات من F إلى S.
- **نوع المشكلة**: تصنيف متعدد الفئات (Multi-class Classification).

## خطوات العمل (Pipeline)

1. **استكشاف البيانات**: فحص الأبعاد، الإحصائيات الوصفية، والقيم الفريدة.
2. **تنظيف البيانات**: حذف الأعمدة النصية غير المفيدة للنموذج (الاسم، العنوان، رقم الهاتف...)، وحذف السجلات التي تفتقد قيمة الهدف.
3. **ترميز البيانات (Encoding)**:
   - `LabelEncoder` للأعمدة الثنائية (has_grad, has_remote).
   - `OrdinalEncoder` لترتيب مستوى الصعوبة (F → S).
   - `One-Hot Encoding` للأعمدة الفئوية (state, type).
4. **معالجة القيم المفقودة**: تعويض بالمتوسط الحسابي (mean) أو بقيمة ثابتة حسب العمود.
5. **تقسيم البيانات**: 80% تدريب / 20% اختبار.
6. **تدريب ومقارنة عدة نماذج**:
   - Decision Tree Classifier
   - Random Forest Classifier (مع تحليل أهمية الخصائص Feature Importance)
   - Support Vector Machine (SVM)
   - K-Nearest Neighbors (KNN) — باستخدام scikit-learn، وأيضًا تطبيق مخصص للخوارزمية من الصفر (Euclidean Distance)
   - Voting Classifier (نموذج تصويت يجمع Decision Tree وSVM وRandom Forest)
7. **التقييم**: Confusion Matrix, Accuracy, Precision, Recall, F1 (Classification Report)، مع Cross Validation (Stratified K-Fold) ومقارنة زمن التدريب/التنبؤ بين النماذج.

## التقنيات والمكتبات المستخدمة

- Python, Jupyter Notebook
- Pandas, NumPy
- Scikit-learn (DecisionTreeClassifier, RandomForestClassifier, SVC, KNeighborsClassifier, VotingClassifier, Pipeline...)
- Matplotlib, Seaborn (التصورات البيانية)

## محتويات المشروع

| الملف | الوصف |
|---|---|
| `ML_Project.ipynb` | النوتبوك الكامل: تنظيف البيانات، الترميز، تدريب النماذج، والمقارنة بينها |
| `japanese_universities.csv` | بيانات الجامعات اليابانية المستخدمة بالمشروع |
