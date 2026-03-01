import React, { useState, useEffect, useRef } from 'react'; import { initializeApp } from 'firebase/app'; import { getAuth, signInAnonymously, signInWithCustomToken, onAuthStateChanged } from 'firebase/auth'; import { getFirestore, doc, onSnapshot, setDoc, enableNetwork, disableNetwork } from 'firebase/firestore'; import { Save, Lock, ChevronRight, Stethoscope as NurseIcon, Upload, Image as ImageIcon, CheckCircle2, ChevronLeft, GraduationCap, BookOpen, Award, User as UserIcon, Phone, Mail, MapPin, Heart, Star, WifiOff } from 'lucide-react'; // --- การตั้งค่า Firebase --- const firebaseConfig = JSON.parse(__firebase_config); const app = initializeApp(firebaseConfig); const auth = getAuth(app); const db = getFirestore(app); const appId = typeof __app_id !== 'undefined' ? __app_id : 'nursing-port-2570'; // --- ระบบดึงรูปภาพสำรอง --- const getPlaceholder = (type) => { const images = { profile: "https://images.unsplash.com/photo-1573496359142-b8d87734a5a2?auto=format&fit=crop&q=80&w=800", nurse_activity: "https://images.unsplash.com/photo-1576091160550-217359f4ecf8?auto=format&fit=crop&q=80&w=800", volunteer: "https://images.unsplash.com/photo-1559027615-cd2673555936?auto=format&fit=crop&q=80&w=800", certificate: "https://images.unsplash.com/photo-1589330694653-ded6df03f754?auto=format&fit=crop&q=80&w=800", leadership: "https://images.unsplash.com/photo-1552664730-d307ca884978?auto=format&fit=crop&q=80&w=800" }; return images[type] || images.nurse_activity; }; // --- ระบบบีบอัดรูปภาพ --- const compressImage = (base64Str, maxWidth = 800, maxHeight = 800) => { return new Promise((resolve) => { const img = new Image(); img.src = base64Str; img.onerror = () => resolve(getPlaceholder('nurse_activity')); img.onload = () => { const canvas = document.createElement('canvas'); let width = img.width; let height = img.height; if (width > height) { if (width > maxWidth) { height *= maxWidth / width; width = maxWidth; } } else { if (height > maxHeight) { width *= maxHeight / height; height = maxHeight; } } canvas.width = width; canvas.height = height; const ctx = canvas.getContext('2d'); ctx.drawImage(img, 0, 0, width, height); resolve(canvas.toDataURL('image/jpeg', 0.6)); }; }); }; const EditableText = ({ value, onChange, className, isAdmin, multiline = false }) => { if (!isAdmin) return {value || "-"}; return multiline ? ( 
 onChange(e.target.value)} className={`bg-blue-50/50 border-b-2 border-blue-400 outline-none w-full p-2 rounded ${className}`} />
  ) : (
    <input type="text" value={value} onChange={(e) => onChange(e.target.value)} className={`bg-blue-50/50 border-b-2 border-blue-400 outline-none p-1 rounded ${className}`} />
  );
};

const ImageUploader = ({ src, className, onImageChange, isAdmin, type = "nurse_activity" }) => {
  const fileInputRef = useRef(null);
  const displayImage = (src && src.trim() !== "") ? src : getPlaceholder(type);
  const [isCompressing, setIsCompressing] = useState(false);

  const handleUpload = async (e) => {
    const file = e.target.files[0];
    if (!file) return;
    setIsCompressing(true);
    const reader = new FileReader();
    reader.onload = async (event) => {
      const result = event.target.result;
      const compressed = await compressImage(result);
      onImageChange(compressed);
      setIsCompressing(false);
    };
    reader.readAsDataURL(file);
  };

  return (
    <div className={`relative group transition-all overflow-hidden bg-slate-200 ${className}`} onClick={() => isAdmin && !isCompressing && fileInputRef.current?.click()}>
      {isCompressing && <div className="absolute inset-0 z-20 bg-blue-900/60 flex flex-col items-center justify-center text-white text-[10px] font-bold"><NurseIcon className="animate-spin mb-1"/> กำลังประมวลผล...</div>}
      <img src={displayImage} className="w-full h-full object-cover" alt="Portfolio" onError={(e) => e.target.src = getPlaceholder(type)} />
      {isAdmin && (
        <div className="absolute inset-0 bg-blue-600/20 opacity-0 group-hover:opacity-100 flex items-center justify-center transition-opacity cursor-pointer">
          <div className="bg-white p-3 rounded-full shadow-xl"><Upload className="text-blue-600" size={24}/></div>
        </div>
      )}
      <input type="file" ref={fileInputRef} onChange={handleUpload} accept="image/*" className="hidden" />
    </div>
  );
};

const App = () => {
  const [user, setUser] = useState(null);
  const [isAdmin, setIsAdmin] = useState(false);
  const [password, setPassword] = useState('');
  const [activePage, setActivePage] = useState(0);
  const [loading, setLoading] = useState(true);
  const [showLogin, setShowLogin] = useState(false);
  const [isSaving, setIsSaving] = useState(false);
  const [connectionError, setConnectionError] = useState(false);
  
  const [portData, setPortData] = useState({
    profile: { 
      name: "ณิชาภัทร ฤทธิ์ทรงเมือง", 
      nickname: "น้องแก้ม", school: "โรงเรียนนารีนุกูล", motto: "พยาบาลด้วยหัวใจ ดูแลด้วยหลักวิชาการ",
      gpax: "3.95", birthDate: "13 มิถุนายน 2553", bloodType: "O", address: "อ.เมือง จ.อุบลราชธานี 34000",
      contact: { tel: "08x-xxx-xxxx", email: "nichaphat.r@email.com", line: "neoy_nurse" },
      skills: ["การปฐมพยาบาลเบื้องต้น (BLS)", "การทำงานภายใต้สภาวะกดดัน", "การสื่อสารภาษอังกฤษ"],
      mainPhoto: "", profilePhoto: "",
      education: [
        { level: "ประถมศึกษา", school: "โรงเรียนอนุบาลอุบลราชธานี", year: "2559-2564", gpax: "4.00" },
        { level: "มัธยมศึกษาตอนต้น", school: "โรงเรียนนารีนุกูล", year: "2565-2567", gpax: "3.98" },
        { level: "มัธยมศึกษาตอนปลาย", school: "โรงเรียนนารีนุกูล (วิทย์-คณิต)", year: "2568-ปัจจุบัน", gpax: "3.95" }
      ],
      sop_content: "เหตุผลที่ข้าพเจ้าปรารถนาจะเข้าศึกษาต่อในคณะพยาบาลศาสตร์ เนื่องจากข้าพเจ้ามีความเชื่อมั่นว่าวิชาชีพพยาบาลเป็นวิชาชีพที่มีเกียรติและได้ช่วยเหลือผู้อื่นอย่างใกล้ชิด ประสบการณ์จากการดูแลคนใกล้ชิดยามเจ็บป่วยทำให้ข้าพเจ้าได้เห็นความสำคัญของการเอาใจใส่และการดูแลที่ถูกต้องตามหลักวิชาการ ข้าพเจ้ามีความอดทน มีจิตอาสา และพร้อมที่จะเรียนรู้เพื่อพัฒนาตนเองให้เป็นพยาบาลวิชาชีพที่มีคุณภาพ เพื่อกลับไปดูแลสุขภาพของคนในชุมชนและสังคมสืบต่อไป",
      academic_activities: [
        { id: 1, title: "ค่ายสานฝันพยาบาลสภากาชาดไทย", desc: "เรียนรู้ทักษะพื้นฐานทางการพยาบาลและการเตรียมความพร้อม", imageUrl: "" },
        { id: 2, title: "โครงงานวิทยาศาสตร์ระดับภาค", desc: "ศึกษาการยับยั้งเชื้อแบคทีเรียด้วยสมุนไพรพื้นถิ่น", imageUrl: "" }
      ],
      volunteer_activities: [
        { id: 1, title: "หน่วยอาสาสมัครปฐมพยาบาล", desc: "ปฏิบัติหน้าที่คัดกรองและปฐมพยาบาลเบื้องต้นในงานกีฬาสี", imageUrl: "" },
        { id: 2, title: "จิตอาสาพัฒนาโรงพยาบาล", desc: "ช่วยเหลือเจ้าหน้าที่ในส่วนงานลงทะเบียนและนำทางผู้ป่วย", imageUrl: "" }
      ],
      leadership_activities: [
        { id: 1, title: "ประธานชมรมยุวกาชาด", desc: "วางแผนและจัดกิจกรรมรณรงค์ด้านสุขภาพในโรงเรียน", imageUrl: "" },
        { id: 2, title: "กรรมการสภานักเรียน", desc: "ประสานงานระหว่างนักเรียนและฝ่ายบริหารโรงเรียน", imageUrl: "" }
      ],
      certificates_high: [
        { id: 1, title: "รางวัลชนะเลิศโครงงานวิทยาศาสตร์", issuer: "วว.", imageUrl: "" },
        { id: 2, title: "เกียรติบัตรเรียนดีเด่น 4.00", issuer: "ร.ร.นารีนุกูล", imageUrl: "" }
      ],
      certificates_moral: [
        { id: 1, title: "เยาวชนต้นแบบด้านจริยธรรม", issuer: "กระทรวงศึกษาธิการ", imageUrl: "" }
      ],
      certificates_others: [
        { id: 1, title: "Basic Life Support Training", issuer: "Thai Red Cross", imageUrl: "" },
        { id: 2, title: "IELTS Score 6.5", issuer: "British Council", imageUrl: "" }
      ]
    }
  });

  // Rule 3: Auth Before Queries
  useEffect(() => {
    const initAuth = async () => {
      try {
        if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
          await signInWithCustomToken(auth, __initial_auth_token);
        } else {
          await signInAnonymously(auth);
        }
      } catch (err) { 
        console.error("Auth Error:", err); 
        setConnectionError(true);
      }
    };
    initAuth();
    const unsubscribe = onAuthStateChanged(auth, (u) => {
      setUser(u);
      if (u) setConnectionError(false);
    });
    return () => unsubscribe();
  }, []);

  // Firestore Sync with Connection Management
  useEffect(() => {
    if (!user) return;
    
    setLoading(true);
    const docRef = doc(db, 'artifacts', appId, 'public', 'data', 'content', 'portfolio_main');
    
    // Attempt to keep Firestore online
    enableNetwork(db).catch(() => {});

    const unsubscribe = onSnapshot(docRef, 
      (docSnap) => {
        if (docSnap.exists()) {
          const data = docSnap.data();
          if (data && data.profile) {
            setPortData(prev => ({
              ...prev,
              ...data,
              profile: { ...prev.profile, ...data.profile }
            }));
          }
        }
        setLoading(false);
        setConnectionError(false);
      }, 
      (error) => {
        console.error("Firestore Listen Error:", error);
        // Don't set loading false immediately to allow retries
        if (error.code === 'unavailable') {
          setConnectionError(true);
        }
        setLoading(false);
      }
    );

    return () => unsubscribe();
  }, [user]);

  const saveData = async () => {
    if (!user || !isAdmin) return;
    setIsSaving(true);
    try {
      const docRef = doc(db, 'artifacts', appId, 'public', 'data', 'content', 'portfolio_main');
      await setDoc(docRef, portData);
      alert("บันทึกข้อมูลเรียบร้อยแล้ว!");
    } catch (err) { 
      console.error("Save Error:", err);
      alert("ไม่สามารถบันทึกได้ กรุณาตรวจสอบการเชื่อมต่ออินเทอร์เน็ต"); 
    }
    finally { setIsSaving(false); }
  };

  const updateField = (path, val) => {
 

