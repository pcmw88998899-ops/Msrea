import React, { useState, useEffect, useRef } from 'react';
import { 
  Send, 
  MessageSquare, 
  User, 
  Bot, 
  Menu, 
  X, 
  Globe, 
  Paperclip, 
  Trash2, 
  Sparkles,
  Plus
} from 'lucide-react';

const API_KEY = ""; 

const App = () => {
  const [chats, setChats] = useState([]); 
  const [activeChatId, setActiveChatId] = useState(null); 
  const [input, setInput] = useState('');
  const [isLoading, setIsLoading] = useState(false);
  const [isSidebarOpen, setIsSidebarOpen] = useState(false); 
  const [useGoogleSearch, setUseGoogleSearch] = useState(false);
  const [selectedImage, setSelectedImage] = useState(null);
  const [dateTimeInfo, setDateTimeInfo] = useState({ time: '', date: '', zone: '' });
  
  const messagesEndRef = useRef(null);
  const fileInputRef = useRef(null);

  // تحديث معلومات الوقت والموقع تلقائياً
  useEffect(() => {
    const updateTime = () => {
      const now = new Date();
      const options = { hour: '2-digit', minute: '2-digit', hour12: true };
      const timeString = now.toLocaleTimeString('ar-SA', options);
      const dateString = now.toLocaleDateString('ar-SA', { weekday: 'long', year: 'numeric', month: 'long', day: 'numeric' });
      const timeZone = Intl.DateTimeFormat().resolvedOptions().timeZone;
      
      setDateTimeInfo({ 
        time: timeString, 
        date: dateString, 
        zone: timeZone 
      });
    };

    updateTime();
    const timer = setInterval(updateTime, 60000);
    return () => clearInterval(timer);
  }, []);

  const scrollToBottom = () => {
    messagesEndRef.current?.scrollIntoView({ behavior: "smooth" });
  };

  useEffect(() => {
    scrollToBottom();
  }, [chats, activeChatId, isLoading]);

  const currentChat = chats.find(c => c.id === activeChatId) || null;

  const startNewChat = () => {
    setActiveChatId(null);
    setInput('');
    setSelectedImage(null);
    if (window.innerWidth < 768) setIsSidebarOpen(false);
  };

  const handleImageSelect = (e) => {
    const file = e.target.files[0];
    if (file) {
      const reader = new FileReader();
      reader.onloadend = () => setSelectedImage(reader.result);
      reader.readAsDataURL(file);
    }
  };

  const fetchGeminiResponse = async (userPrompt, chatHistory = [], imageBase64 = null, retries = 0) => {
    const systemPrompt = `أنت Nabha، مساعد ذكي ومباشر جداً من تطوير Novaplay Studio.
    قواعد الإجابة:
    1. ادخل في صلب الموضوع فوراً. لا تستخدم مقدمات ترحيبية إلا إذا حياك المستخدم.
    2. أنت تمتلك ذاكرة كاملة للمحادثة الحالية؛ افهم السياق جيداً وأجب بناءً على الرسائل السابقة.
    3. إذا طلب منك المستخدم تكرار شيء أو سألك عن موضوع ذكر سابقاً، فعد إلى سجل المحادثة وأجب بدقة.
    
    معلومات الوقت الحالية: ${dateTimeInfo.time} | التاريخ: ${dateTimeInfo.date}
    المنطقة الزمنية: ${dateTimeInfo.zone}`;
    
    // بناء هيكل الرسائل مع الذاكرة (History)
    // تحويل التاريخ البرمجي من التطبيق إلى تنسيق يفهمه Gemini
    const contents = chatHistory.map(msg => ({
      role: msg.role === 'user' ? 'user' : 'model',
      parts: [{ text: msg.text }]
    }));

    // إضافة الرسالة الحالية (والصورة إن وجدت)
    const currentMessageParts = [{ text: userPrompt || "حلل هذا" }];
    if (imageBase64) {
      const base64Data = imageBase64.split(',')[1];
      currentMessageParts.push({ inlineData: { mimeType: "image/png", data: base64Data } });
    }

    contents.push({
      role: 'user',
      parts: currentMessageParts
    });

    const payload = {
      contents,
      systemInstruction: { parts: [{ text: systemPrompt }] },
      ...(useGoogleSearch && { tools: [{ "google_search": {} }] })
    };

    try {
      const response = await fetch(
        `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${API_KEY}`,
        {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify(payload)
        }
      );
      const result = await response.json();
      return {
        text: result.candidates?.[0]?.content?.parts?.[0]?.text,
        sources: result.candidates?.[0]?.groundingMetadata?.groundingAttributions?.map(a => ({
          uri: a.web?.uri, title: a.web?.title
        }))
      };
    } catch (error) {
      if (retries < 5) {
        const delays = [1000, 2000, 4000, 8000, 16000];
        await new Promise(r => setTimeout(r, delays[retries]));
        return fetchGeminiResponse(userPrompt, chatHistory, imageBase64, retries + 1);
      }
      throw error;
    }
  };

  const handleSend = async (customText = null) => {
    const textToSubmit = customText || input;
    if (!textToSubmit.trim() && !selectedImage || isLoading) return;

    let chatId = activeChatId;
    let history = [];
    
    if (!chatId) {
      chatId = Date.now().toString();
      const newChat = { id: chatId, title: textToSubmit.slice(0, 30), messages: [] };
      setChats(prev => [newChat, ...prev]);
      setActiveChatId(chatId);
    } else {
      const chat = chats.find(c => c.id === chatId);
      if (chat) history = chat.messages;
    }

    const userMsg = { role: 'user', text: textToSubmit, image: selectedImage };
    setChats(prev => prev.map(c => c.id === chatId ? { ...c, messages: [...c.messages, userMsg] } : c));
    
    const tempImg = selectedImage;
    setInput('');
    setSelectedImage(null);
    setIsLoading(true);

    try {
      const response = await fetchGeminiResponse(textToSubmit, history, tempImg);
      const botMsg = { role: 'bot', text: response.text, sources: response.sources || [] };
      setChats(prev => prev.map(c => c.id === chatId ? { ...c, messages: [...c.messages, botMsg] } : c));
    } catch (e) {
      setChats(prev => prev.map(c => c.id === chatId ? { ...c, messages: [...c.messages, { role: 'bot', text: "عذراً، واجهت مشكلة في تذكر ما قلناه. حاول مجدداً.", isError: true }] } : c));
    } finally {
      setIsLoading(false);
    }
  };

  return (
    <div className="flex h-screen bg-[#111] text-gray-100 font-sans overflow-hidden" dir="rtl">
      {isSidebarOpen && (
        <div 
          className="fixed inset-0 bg-black/70 z-40 md:hidden backdrop-blur-md"
          onClick={() => setIsSidebarOpen(false)}
        />
      )}

      {/* القائمة الجانبية */}
      <div className={`fixed md:relative z-50 h-full bg-[#050505] transition-all duration-300 border-l border-white/5 flex flex-col ${isSidebarOpen ? 'w-72' : 'w-0 md:w-0'}`}>
        <div className="p-4 flex items-center justify-between">
            {isSidebarOpen && (
              <button onClick={startNewChat} className="flex items-center gap-2 bg-white/5 hover:bg-white/10 px-4 py-2 rounded-xl transition-all group">
                <Plus size={18} className="text-emerald-400 group-hover:rotate-90 transition-transform duration-300" />
                <span className="text-sm font-bold">دردشة جديدة</span>
              </button>
            )}
           {isSidebarOpen && (
             <button onClick={() => setIsSidebarOpen(false)} className="md:hidden p-2 text-gray-400">
               <X size={24} />
             </button>
           )}
        </div>
        
        <div className="flex-1 overflow-y-auto px-4 py-2 space-y-2 mt-2">
          {chats.map(chat => (
            <div 
              key={chat.id} 
              onClick={() => { setActiveChatId(chat.id); if(window.innerWidth < 768) setIsSidebarOpen(false); }}
              className={`flex items-center justify-between p-3 rounded-xl cursor-pointer group transition-all ${activeChatId === chat.id ? 'bg-white/10' : 'hover:bg-white/5'}`}
            >
              <div className="flex items-center gap-3 truncate">
                <MessageSquare size={16} className={activeChatId === chat.id ? 'text-emerald-400' : 'text-gray-600'} />
                <span className="text-sm truncate font-medium">{chat.title}</span>
              </div>
              <Trash2 size={14} onClick={(e) => { e.stopPropagation(); setChats(chats.filter(c => c.id !== chat.id)); if(activeChatId===chat.id) setActiveChatId(null); }} className="opacity-0 group-hover:opacity-100 text-gray-700 hover:text-red-500 transition-opacity" />
            </div>
          ))}
        </div>
      </div>

      {/* الواجهة الرئيسية */}
      <div className="flex-1 flex flex-col relative bg-[#111] overflow-hidden">
        <header className="h-16 flex items-center justify-between px-6 border-b border-white/5 bg-[#111]/80 backdrop-blur-xl z-30 shrink-0">
          <div className="flex items-center gap-4">
            <button onClick={() => setIsSidebarOpen(true)} className="p-2 hover:bg-white/5 rounded-lg transition-colors">
              <Menu size={20} />
            </button>
            <div className="flex flex-col cursor-pointer" onClick={startNewChat}>
              <span className="font-black text-xl tracking-tighter text-white leading-tight">Nabha</span>
              <span className="text-[8px] font-bold text-gray-600 uppercase tracking-widest -mt-1">Novaplay studio ®</span>
            </div>
          </div>
          
          <button onClick={() => setUseGoogleSearch(!useGoogleSearch)} className={`flex items-center gap-2 px-4 py-1.5 rounded-full text-[10px] font-black transition-all ${useGoogleSearch ? 'bg-blue-600 shadow-lg shadow-blue-600/20 text-white' : 'bg-[#222] text-gray-500'}`}>
            <Globe size={12} />
            {useGoogleSearch ? 'بحث مباشر' : 'بحث متوقف'}
          </button>
        </header>

        <main className="flex-1 overflow-y-auto pt-6 pb-24 scroll-smooth">
          <div className="max-w-3xl mx-auto px-6 w-full">
            {!activeChatId || (currentChat && currentChat.messages.length === 0) ? (
              <div className="mt-20 flex flex-col items-center animate-in fade-in slide-in-from-bottom-8 duration-1000">
                <div className="w-20 h-20 bg-emerald-500 rounded-3xl flex items-center justify-center mb-8 shadow-2xl shadow-emerald-500/20 relative">
                  <Bot size={40} className="text-black" />
                  <Sparkles className="absolute -top-2 -right-2 text-white fill-white" size={20} />
                </div>
                <div className="grid grid-cols-1 md:grid-cols-2 gap-3 w-full">
                  {["ما اسمك؟", "كم الساعة الآن؟", "ساعدني في كتابة قصة", "أفكار مشاريع تقنية"].map((s, i) => (
                    <button key={i} onClick={() => handleSend(s)} className="p-4 text-right bg-[#1a1a1a] hover:bg-[#222] border border-white/5 rounded-2xl transition-all hover:scale-[1.01]">
                      <span className="font-bold text-gray-400 text-sm">{s}</span>
                    </button>
                  ))}
                </div>
              </div>
            ) : (
              <div className="space-y-12 pb-10 w-full">
                {currentChat.messages.map((msg, i) => (
                  <div key={i} className="flex gap-4 md:gap-6 group animate-in fade-in slide-in-from-bottom-2 w-full">
                    <div className={`w-9 h-9 md:w-10 md:h-10 rounded-2xl flex items-center justify-center shrink-0 shadow-lg ${msg.role === 'user' ? 'bg-[#333]' : 'bg-emerald-600'}`}>
                      {msg.role === 'user' ? <User size={18} /> : <Bot size={18} />}
                    </div>
                    <div className="flex-1 pt-1 min-w-0 overflow-hidden">
                      {msg.image && (
                        <div className="max-w-full mb-4">
                          <img 
                            src={msg.image} 
                            className="max-w-full max-h-[400px] object-contain rounded-2xl border border-white/10 shadow-2xl bg-black" 
                            alt="معاينة" 
                          />
                        </div>
                      )}
                      <div className="text-[16px] leading-[1.7] text-gray-200 whitespace-pre-wrap break-words prose prose-invert">{msg.text}</div>
                    </div>
                  </div>
                ))}
                {isLoading && (
                  <div className="flex gap-6 animate-pulse">
                    <div className="w-10 h-10 rounded-2xl bg-gray-800 flex items-center justify-center shrink-0">
                      <Bot size={20} className="text-gray-700" />
                    </div>
                    <div className="flex-1 space-y-3 pt-4">
                      <div className="h-2.5 w-full bg-white/5 rounded-full" />
                      <div className="h-2.5 w-3/4 bg-white/5 rounded-full" />
                    </div>
                  </div>
                )}
                <div ref={messagesEndRef} />
              </div>
            )}
          </div>
        </main>

        <footer className="absolute bottom-0 w-full bg-gradient-to-t from-[#111] via-[#111] to-transparent pb-8 pt-4 px-4 md:px-6">
          <div className="max-w-3xl mx-auto">
            {selectedImage && (
              <div className="mb-4 relative inline-block">
                <img src={selectedImage} className="h-20 w-20 object-cover rounded-2xl border-2 border-emerald-500 shadow-xl" alt="معاينة" />
                <button onClick={() => setSelectedImage(null)} className="absolute -top-2 -right-2 bg-red-500 rounded-full p-1 shadow-xl hover:bg-red-600 transition-colors"><X size={12} /></button>
              </div>
            )}
            <div className="relative flex items-end bg-[#1a1a1a] rounded-[28px] border border-white/5 focus-within:border-white/10 transition-all shadow-2xl px-2">
              <input type="file" ref={fileInputRef} onChange={handleImageSelect} className="hidden" accept="image/*" />
              <button onClick={() => fileInputRef.current.click()} className="p-4 text-gray-500 hover:text-white transition-colors">
                <Paperclip size={22} />
              </button>
              <textarea
                rows="1"
                value={input}
                onChange={(e) => setInput(e.target.value)}
                onKeyDown={(e) => e.key === 'Enter' && !e.shiftKey && (e.preventDefault(), handleSend())}
                placeholder="تحدث مع نبهة المطور..."
                className="w-full py-5 px-2 bg-transparent outline-none resize-none text-gray-100 placeholder:text-gray-700 max-h-40"
              />
              <button onClick={() => handleSend()} className={`m-2.5 p-3.5 rounded-[20px] transition-all shrink-0 ${input.trim() || selectedImage ? 'bg-white text-black' : 'bg-[#222] text-gray-700 opacity-50'}`}>
                <Send size={18} />
              </button>
            </div>
          </div>
        </footer>
      </div>
      
      <style>{`
        ::-webkit-scrollbar { width: 0px; }
        .break-words { overflow-wrap: break-word; word-wrap: break-word; }
      `}</style>
    </div>
  );
};

export default App;
