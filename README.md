import React, { useState, useEffect } from 'react';
import { 
  Mail, 
  MessageCircle, 
  Phone, 
  Users, 
  GraduationCap, 
  Globe, 
  CheckCircle2, 
  ArrowRight,
  Heart,
  Hotel,
  Truck,
  Utensils,
  Factory,
  ChevronRight,
  MapPin,
  Briefcase
} from 'lucide-react';

const App = () => {
  const [isScrolled, setIsScrolled] = useState(false);

  useEffect(() => {
    const handleScroll = () => {
      setIsScrolled(window.scrollY > 50);
    };
    window.addEventListener('scroll', handleScroll);
    return () => window.removeEventListener('scroll', handleScroll);
  }, []);

  const navItems = [
    { id: 'about', label: '会社概要' },
    { id: 'service', label: '事業内容' },
    { id: 'education', label: '教育方針' },
    { id: 'industry', label: '対応職種' },
  ];

  // 青金（Green Gold / Champagne Gold）のカラーパレット定義
  // Main: #C5B888 (落ち着いた青金)
  // Light: #E8E0C0 (明るい輝き)
  
  return (
    <div className="min-h-screen bg-slate-50 font-sans text-slate-700 selection:bg-[#C5B888] selection:text-white overflow-x-hidden">
      
      {/* Navigation */}
      <nav className={`fixed w-full z-50 transition-all duration-700 ${isScrolled ? 'bg-[#0F172A]/95 backdrop-blur-md shadow-md py-4' : 'bg-transparent py-6'}`}>
        <div className="container mx-auto px-6 flex justify-between items-center">
          <a href="#" className="flex items-center gap-3 group">
            {/* Logo Mark */}
            <div className={`w-11 h-11 border-[1.5px] flex items-center justify-center font-serif font-bold text-xl transition-colors duration-500 ${isScrolled ? 'border-[#C5B888] text-[#C5B888]' : 'border-[#E8E0C0] text-[#E8E0C0]'}`}>
              AAA
            </div>
            {/* Logo Text */}
            <div className={`font-bold tracking-tight leading-tight transition-colors duration-500 text-white`}>
              All Asia Agency<br/>
              <span className={`text-[10px] font-normal tracking-[0.2em] uppercase block mt-1 ${isScrolled ? 'text-[#C5B888]' : 'text-[#E8E0C0]'}`}>Global Talent Service</span>
            </div>
          </a>
          
          <div className="hidden lg:flex items-center space-x-1">
            {navItems.map((item) => (
              <a 
                key={item.id} 
                href={`#${item.id}`} 
                className={`px-5 py-2 text-sm font-medium transition-all duration-300 relative group tracking-wider text-white hover:text-[#C5B888]`}
              >
                {item.label}
                <span className={`absolute bottom-0 left-1/2 -translate-x-1/2 w-0 h-[1px] transition-all duration-300 group-hover:w-1/3 bg-[#E8E0C0]`}></span>
              </a>
            ))}
            <a 
              href="#contact" 
              className={`ml-8 px-8 py-3 rounded-sm text-sm font-bold transition-all shadow-[0_4px_14px_0_rgba(0,0,0,0.39)] hover:shadow-[0_6px_20px_rgba(197,184,136,0.23)] hover:-translate-y-0.5 tracking-wide border ${
                isScrolled 
                  ? 'bg-transparent border-[#C5B888] text-[#C5B888] hover:bg-[#C5B888] hover:text-[#0F172A]' 
                  : 'bg-[#C5B888] border-[#C5B888] text-[#0F172A] hover:bg-[#E8E0C0] hover:border-[#E8E0C0]'
              }`}
            >
              お問い合わせ
            </a>
          </div>
        </div>
      </nav>

      {/* Hero Section */}
      <section className="relative h-screen min-h-[700px] flex items-center justify-center overflow-hidden bg-[#050505]">
        <div className="absolute inset-0 z-0">
          {/* Education/Classroom Image */}
          <img 
            src="https://images.unsplash.com/photo-1524178232363-1fb2b075b655?auto=format&fit=crop&q=80" 
            alt="Education and Training" 
            className="w-full h-full object-cover scale-105 opacity-50 grayscale-[30%] contrast-110" 
          />
          {/* Dark Overlay for text readability */}
          <div className="absolute inset-0 bg-black/60"></div>
          {/* Subtle Grid Pattern */}
          <div className="absolute inset-0 opacity-[0.05]" style={{ backgroundImage: 'linear-gradient(#C5B888 1px, transparent 1px), linear-gradient(90deg, #C5B888 1px, transparent 1px)', backgroundSize: '60px 60px' }}></div>
        </div>

        <div className="container mx-auto px-6 relative z-10 pt-20">
          <div className="max-w-5xl mx-auto text-center animate-fade-in-up">
            <div className="inline-flex items-center gap-4 px-6 py-2 border border-[#C5B888]/30 bg-[#0F172A]/40 text-[#E8E0C0] text-xs font-medium mb-10 tracking-[0.2em] uppercase backdrop-blur-sm rounded-sm">
              <span className="w-1.5 h-1.5 bg-[#C5B888] rounded-full animate-pulse"></span>
              特定技能・エンジニア人材支援のスペシャリスト
            </div>
            
            <h1 className="text-4xl md:text-6xl lg:text-7xl font-bold text-white leading-[1.2] mb-10 tracking-tight font-serif drop-shadow-lg">
              その人材は、<br />
              企業の<span className="text-transparent bg-clip-text bg-gradient-to-br from-[#F5F1E0] via-[#C5B888] to-[#8F845B] relative inline-block px-2">未来</span>を変える力になる。
            </h1>
            
            <p className="text-lg md:text-xl text-white max-w-2xl mx-auto mb-16 leading-relaxed font-light drop-shadow-md">
              ミャンマー、ネパールなどアジア各国から、<br className="hidden md:block"/>
              自社独自の「徹底教育」を経て日本へ。<br className="hidden md:block"/>
              単なるマッチングではなく、<span className="text-[#E8E0C0] border-b border-[#C5B888]/50 pb-1 font-normal">定着する人材育成</span>を実現します。
            </p>
            
            <div className="flex flex-col sm:flex-row gap-6 justify-center">
              <a href="#contact" className="group bg-gradient-to-br from-[#D4C99E] to-[#B0A26F] hover:to-[#C5B888] text-[#0F172A] px-12 py-4 rounded-sm font-bold text-lg transition-all shadow-[0_0_20px_rgba(197,184,136,0.3)] hover:shadow-[0_0_30px_rgba(197,184,136,0.5)] flex items-center justify-center tracking-wider">
                無料で相談する
                <ArrowRight className="ml-2 w-5 h-5 group-hover:translate-x-1 transition-transform opacity-80" />
              </a>
              <a href="#service" className="group px-12 py-4 rounded-sm font-bold text-lg transition-all border border-white/50 text-white hover:bg-white/10 hover:border-white flex items-center justify-center tracking-wider shadow-lg">
                事業内容を見る
                <ChevronRight className="ml-1 w-5 h-5 group-hover:text-[#E8E0C0] transition-colors" />
              </a>
            </div>
          </div>
        </div>
        
        {/* Scroll Indicator */}
        <div className="absolute bottom-10 left-1/2 -translate-x-1/2 flex flex-col items-center gap-2 opacity-80">
           <div className="w-[1px] h-16 bg-gradient-to-b from-transparent via-[#C5B888] to-transparent"></div>
           <span className="text-[10px] text-[#C5B888] tracking-widest uppercase">Scroll</span>
        </div>
      </section>

      {/* About / Mission Section */}
      <section id="about" className="py-32 bg-[#0F172A] relative overflow-hidden">
        <div className="absolute top-0 right-0 w-1/3 h-full bg-[#131C33]"></div>
        
        <div className="container mx-auto px-6 relative z-10">
          <div className="flex flex-col lg:flex-row gap-20 items-center">
            <div className="lg:w-1/2 relative">
              <div className="relative z-10">
                {/* Image with Gold Frame effect */}
                <div className="absolute -top-6 -left-6 w-full h-full border border-[#C5B888]/30 z-0"></div>
                <img src="https://images.unsplash.com/photo-1556761175-5973dc0f32e7?auto=format&fit=crop&q=80" alt="Meeting" className="w-full h-auto object-cover grayscale contrast-125 relative z-10 shadow-2xl" />
              </div>
              
              {/* Quote Box */}
              <div className="absolute -bottom-10 -right-10 bg-[#050505] p-10 text-white max-w-sm shadow-2xl z-20 border-t border-[#C5B888]">
                <p className="text-sm italic font-serif mb-6 text-slate-300 leading-relaxed">
                  "人材のミスマッチを防ぐことが、<br/>私たちの最大の使命です。"
                </p>
                <div className="flex items-center gap-4">
                  <div className="h-[1px] w-10 bg-[#C5B888]"></div>
                  <div>
                    <p className="text-xs font-bold text-[#C5B888] uppercase tracking-widest mb-1">Representative</p>
                    <p className="text-sm font-serif">長谷川 豊</p>
                  </div>
                </div>
              </div>
            </div>

            <div className="lg:w-1/2 text-white">
              <span className="text-[#C5B888] font-bold tracking-[0.2em] uppercase text-xs mb-4 block">About Us</span>
              <h2 className="text-3xl md:text-5xl font-bold mb-10 leading-tight font-serif">
                日本企業の人材不足に、<br />
                <span className="text-[#E8E0C0] decoration-[#C5B888]/50 underline underline-offset-8 decoration-1">確かな「質」</span>でお応えします。
              </h2>
              <div className="space-y-8 text-slate-400 leading-loose font-light text-sm md:text-base">
                <p>
                  特定技能制度が始まり、多くの外国人が日本で働くようになりました。しかし、言語の壁や文化の違い、そして事前の認識不足による早期離職は、企業様にとっても働く本人にとっても不幸なことです。
                </p>
                <p>
                  AAA（All Asia Agency）は、単なる「紹介」にとどまりません。
                  現地教育機関と連携し、入国前に徹底した日本語教育、日本のマナー、そして職種ごとの専門知識を教育。
                  「長く働き、共に成長できる」人材の育成と輩出に全力を注いでいます。
                </p>
              </div>
              
              <div className="mt-16 grid grid-cols-3 gap-8 border-t border-white/10 pt-10">
                <div className="text-center lg:text-left">
                   <span className="text-4xl font-light text-[#C5B888] block mb-2 font-serif">N2</span>
                   <span className="text-[10px] text-slate-500 uppercase tracking-widest">Target Level</span>
                </div>
                <div className="text-center lg:text-left">
                   <span className="text-4xl font-light text-[#C5B888] block mb-2 font-serif">5+</span>
                   <span className="text-[10px] text-slate-500 uppercase tracking-widest">Industries</span>
                </div>
                <div className="text-center lg:text-left">
                   <span className="text-4xl font-light text-[#C5B888] block mb-2 font-serif">20<span className="text-lg ml-1">th</span></span>
                   <span className="text-[10px] text-slate-500 uppercase tracking-widest">Experience</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      {/* Services Section */}
      <section id="service" className="py-32 bg-[#F8F9FA] border-t border-slate-200">
        <div className="container mx-auto px-6">
          <div className="flex flex-col md:flex-row md:items-end justify-between mb-20 gap-6">
            <div>
              <span className="text-[#8F845B] font-bold tracking-[0.2em] uppercase text-xs mb-4 block">Our Services</span>
              <h2 className="text-4xl font-bold text-[#0F172A] font-serif">AAAの事業内容</h2>
            </div>
            <p className="text-slate-600 max-w-md text-sm leading-relaxed border-l border-[#C5B888] pl-6 py-2">
              人材紹介から、現地での教育支援、そして貴社の海外進出まで。<br/>アジアビジネスをトータルでサポートします。
            </p>
          </div>

          <div className="grid md:grid-cols-3 gap-0">
            {/* Service 1 */}
            <div className="bg-white p-12 border border-slate-100 hover:border-[#C5B888]/50 transition-all duration-500 group relative z-10 hover:z-20 hover:shadow-2xl">
              <div className="w-16 h-16 bg-[#0F172A] text-[#C5B888] flex items-center justify-center mb-10 group-hover:bg-[#C5B888] group-hover:text-[#0F172A] transition-colors duration-500">
                <Users size={32} strokeWidth={1.5} />
              </div>
              <h3 className="text-2xl font-bold text-[#0F172A] mb-6 font-serif">外国人材紹介</h3>
              <p className="text-slate-600 text-sm leading-relaxed mb-10">
                特定技能人材、エンジニアなど、貴社のニーズに合わせた最適な人材をご紹介します。面接設定から入国手続きまでスムーズに対応。
              </p>
              <ul className="space-y-4">
                <li className="flex items-center text-xs font-bold text-[#0F172A] tracking-wider uppercase">
                  <span className="w-2 h-[1px] bg-[#C5B888] mr-3"></span>
                  特定技能（1号・2号）
                </li>
                <li className="flex items-center text-xs font-bold text-[#0F172A] tracking-wider uppercase">
                  <span className="w-2 h-[1px] bg-[#C5B888] mr-3"></span>
                  エンジニア・高度人材
                </li>
              </ul>
            </div>

            {/* Service 2 */}
            <div className="bg-white p-12 border border-slate-100 border-l-0 hover:border-[#C5B888]/50 transition-all duration-500 group relative z-10 hover:z-20 hover:shadow-2xl">
              <div className="w-16 h-16 bg-[#0F172A] text-[#C5B888] flex items-center justify-center mb-10 group-hover:bg-[#C5B888] group-hover:text-[#0F172A] transition-colors duration-500">
                <GraduationCap size={32} strokeWidth={1.5} />
              </div>
              <h3 className="text-2xl font-bold text-[#0F172A] mb-6 font-serif">教育・送出支援</h3>
              <p className="text-slate-600 text-sm leading-relaxed mb-10">
                現地の日本語学校や専門学校と提携し、教育カリキュラムを監修。送出機関へのコンサルティングも行い、教育の質を高めています。
              </p>
              <ul className="space-y-4">
                <li className="flex items-center text-xs font-bold text-[#0F172A] tracking-wider uppercase">
                  <span className="w-2 h-[1px] bg-[#C5B888] mr-3"></span>
                  日本語・マナー教育指導
                </li>
                <li className="flex items-center text-xs font-bold text-[#0F172A] tracking-wider uppercase">
                  <span className="w-2 h-[1px] bg-[#C5B888] mr-3"></span>
                  専門スキル教育導入
                </li>
              </ul>
            </div>

            {/* Service 3 */}
            <div className="bg-white p-12 border border-slate-100 border-l-0 hover:border-[#C5B888]/50 transition-all duration-500 group relative z-10 hover:z-20 hover:shadow-2xl">
              <div className="w-16 h-16 bg-[#0F172A] text-[#C5B888] flex items-center justify-center mb-10 group-hover:bg-[#C5B888] group-hover:text-[#0F172A] transition-colors duration-500">
                <Briefcase size={32} strokeWidth={1.5} />
              </div>
              <h3 className="text-2xl font-bold text-[#0F172A] mb-6 font-serif">海外進出支援</h3>
              <p className="text-slate-600 text-sm leading-relaxed mb-10">
                ベトナムを中心としたアジア各国への企業進出をサポート。現地法人の設立、拠点開設、市場調査など、実務に精通した代表が伴走します。
              </p>
              <ul className="space-y-4">
                <li className="flex items-center text-xs font-bold text-[#0F172A] tracking-wider uppercase">
                  <span className="w-2 h-[1px] bg-[#C5B888] mr-3"></span>
                  現地法人設立・登記
                </li>
                <li className="flex items-center text-xs font-bold text-[#0F172A] tracking-wider uppercase">
                  <span className="w-2 h-[1px] bg-[#C5B888] mr-3"></span>
                  パートナー企業マッチング
                </li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      {/* Education Policy */}
      <section id="education" className="py-32 bg-[#0F172A] text-white relative">
        <div className="container mx-auto px-6 relative z-10">
          <div className="flex flex-col md:flex-row items-start justify-between mb-24 gap-12 border-b border-white/10 pb-12">
            <div className="md:w-1/2">
              <span className="text-[#C5B888] font-bold tracking-[0.2em] uppercase text-xs mb-4 block">Our Policy</span>
              <h2 className="text-3xl md:text-5xl font-bold leading-tight font-serif">
                「入国後」に差が出る。<br/>
                AAAの徹底した教育方針
              </h2>
            </div>
            <div className="md:w-1/2 text-slate-400 text-sm leading-loose pt-2 font-light">
              AAAでは、単に試験に合格することだけをゴールにしていません。<br/>
              日本で長く生活し、キャリアアップしていくための「人間力」と「基礎力」を入国前に養います。
            </div>
          </div>

          <div className="grid md:grid-cols-2 lg:grid-cols-4 gap-12">
            {[
              {
                title: "ミスマッチ防止",
                desc: "試験前に進路相談を実施。本人の性格・特徴・経験を深く理解し、最適な職種と企業への就職をサポートします。"
              },
              {
                title: "教師への指導",
                desc: "教育の質は教師で決まります。定期的に全校の先生へ日本語教育法や特定技能の指導ノウハウを共有・指導しています。"
              },
              {
                title: "特定技能2号へ",
                desc: "目先の就職だけでなく、将来の「特定技能2号」取得を見据え、N2レベルや必要資格の取得目標を設定させます。"
              },
              {
                title: "日本生活教育",
                desc: "入国後のトラブルを防ぐため、ゴミ出し、自転車ルール、防災知識など、日本の生活習慣を徹底的に教え込みます。"
              }
            ].map((item, idx) => (
              <div key={idx} className="group">
                <div className="text-4xl font-light text-[#504a35] mb-8 font-serif group-hover:text-[#C5B888] transition-colors duration-500">0{idx + 1}</div>
                <h4 className="text-xl font-bold mb-6 text-[#E8E0C0] font-serif">{item.title}</h4>
                <p className="text-sm text-slate-500 leading-relaxed group-hover:text-slate-300 transition-colors">{item.desc}</p>
              </div>
            ))}
          </div>
        </div>
      </section>

      {/* Industries (Specific Skills) */}
      <section id="industry" className="py-32 bg-white">
        <div className="container mx-auto px-6">
          <div className="text-center mb-20">
            <span className="text-[#8F845B] font-bold tracking-[0.2em] uppercase text-xs mb-4 block">Industries</span>
            <h2 className="text-4xl font-bold text-[#0F172A] font-serif">特定技能・対応職種と教育内容</h2>
            <div className="w-[1px] h-12 bg-[#C5B888] mx-auto mt-8"></div>
          </div>

          <div className="space-y-12 max-w-6xl mx-auto">
            {/* Featured Industries with Gold Accent */}
            <div className="grid md:grid-cols-2 gap-8">
              {/* Care Worker */}
              <div className="bg-[#FDFCF8] p-12 border border-[#EBE8D6] flex flex-col items-start transition-colors duration-500 hover:border-[#C5B888]">
                <div className="w-14 h-14 bg-[#0F172A] text-[#C5B888] flex items-center justify-center mb-8">
                  <Heart size={28} strokeWidth={1.5} />
                </div>
                <h3 className="text-2xl font-bold text-[#0F172A] mb-6 font-serif">介護</h3>
                <p className="text-slate-600 text-sm leading-relaxed mb-8 flex-grow">
                  入国前に、現地の介護施設での実践トレーニングを行います。座学だけでなく、実際の現場での身体介助やコミュニケーションを体験。将来の介護福祉士取得も視野に入れています。
                </p>
                <div className="px-4 py-2 bg-[#C5B888]/10 text-[#8F845B] text-[10px] font-bold tracking-widest uppercase border border-[#C5B888]/20">
                  Practical Training
                </div>
              </div>

              {/* Hospitality */}
              <div className="bg-[#FDFCF8] p-12 border border-[#EBE8D6] flex flex-col items-start transition-colors duration-500 hover:border-[#C5B888]">
                <div className="w-14 h-14 bg-[#0F172A] text-[#C5B888] flex items-center justify-center mb-8">
                  <Hotel size={28} strokeWidth={1.5} />
                </div>
                <h3 className="text-2xl font-bold text-[#0F172A] mb-6 font-serif">宿泊業</h3>
                <p className="text-slate-600 text-sm leading-relaxed mb-8 flex-grow">
                  現地提携のホテル観光業専門学校にて、フロント業務、予約対応、ベッドメイキングなどの実務研修を実施。日本の「おもてなし」マナーを重点的に学びます。
                </p>
                <div className="px-4 py-2 bg-[#C5B888]/10 text-[#8F845B] text-[10px] font-bold tracking-widest uppercase border border-[#C5B888]/20">
                  Hospitality
                </div>
              </div>
            </div>

            {/* Other Industries Grid */}
            <div className="grid md:grid-cols-3 gap-8">
               {[
                 { icon: <Truck size={24} strokeWidth={1.5} />, title: "自動車運送業", desc: "入国待機期間中に外国免許切替試験対策授業を実施。日本の複雑な交通ルールを徹底指導。" },
                 { icon: <Utensils size={24} strokeWidth={1.5} />, title: "外食業", desc: "現地の調理師学校にて食品衛生と調理知識を学習。日本食レストランでのホール実務も経験。" },
                 { icon: <Factory size={24} strokeWidth={1.5} />, title: "飲食料品製造業", desc: "業界20年の代表自らが現地の先生を指導。現場の衛生管理や効率的な作業方法を伝授。" }
               ].map((item, idx) => (
                 <div key={idx} className="bg-white p-10 border border-slate-100 hover:shadow-lg hover:border-[#C5B888]/30 transition-all duration-300">
                   <div className="w-12 h-12 bg-[#F1F0EB] text-[#8F845B] rounded-full flex items-center justify-center mb-6">
                     {item.icon}
                   </div>
                   <h4 className="text-lg font-bold mb-4 text-[#0F172A] font-serif">{item.title}</h4>
                   <p className="text-sm text-slate-600 leading-relaxed">
                     {item.desc}
                   </p>
                 </div>
               ))}
            </div>
          </div>
        </div>
      </section>

      {/* Contact Section */}
      <section id="contact" className="py-32 bg-[#050505] text-white relative">
        <div className="container mx-auto px-6">
          <div className="grid lg:grid-cols-2 gap-20">
            {/* Info */}
            <div>
              <span className="text-[#C5B888] font-bold tracking-[0.2em] uppercase text-xs mb-4 block">Contact Us</span>
              <h2 className="text-4xl md:text-5xl font-bold mb-10 font-serif">お問い合わせ</h2>
              <p className="text-slate-400 text-base mb-16 font-light leading-relaxed">
                人材採用に関するご相談、資料請求など、お気軽にお問い合わせください。<br/>
                代表・長谷川または担当スタッフより迅速にご連絡いたします。
              </p>

              <div className="space-y-6">
                <div className="p-8 border border-white/10 bg-[#0A0A0A]">
                  <h3 className="text-xl font-bold mb-6 font-serif text-white tracking-wide">All Asia Agency</h3>
                  <div className="space-y-4 text-sm text-slate-400">
                    <div className="flex items-center">
                      <Users size={16} className="mr-4 text-[#C5B888]" />
                      <span className="tracking-wider">代表：長谷川 豊 (Yutaka Hasegawa)</span>
                    </div>
                    <div className="flex items-start">
                      <MapPin size={16} className="mr-4 mt-1 text-[#C5B888]" />
                      <span className="tracking-wider leading-relaxed">193/3A Hoa Long, Lai Thieu Wd,<br/>Ho Chi Minh City, Viet nam</span>
                    </div>
                  </div>
                </div>

                <div className="grid sm:grid-cols-2 gap-4">
                  <a href="mailto:office@aasiaa.jp" className="flex items-center p-5 bg-[#0A0A0A] border border-white/10 hover:border-[#C5B888]/50 hover:bg-[#C5B888]/5 transition-all group">
                    <Mail className="w-5 h-5 mr-4 text-[#C5B888]" />
                    <span className="text-xs font-bold tracking-widest uppercase">Email Support</span>
                  </a>
                  <a href="tel:+84822730821" className="flex items-center p-5 bg-[#0A0A0A] border border-white/10 hover:border-[#C5B888]/50 hover:bg-[#C5B888]/5 transition-all group">
                    <Phone className="w-5 h-5 mr-4 text-[#C5B888]" />
                    <span className="text-xs font-bold tracking-widest uppercase">WhatsApp / Viber</span>
                  </a>
                </div>
                
                <a href="https://line.me/ti/p/iF89h8cdjs" className="flex items-center justify-center p-5 bg-[#06C755] text-white font-bold tracking-widest hover:bg-[#05b34c] transition-all shadow-lg hover:shadow-green-900/50">
                  <MessageCircle className="w-6 h-6 mr-3" />
                  LINEでお問い合わせ
                </a>
              </div>
            </div>

            {/* Form */}
            <div className="bg-white p-10 md:p-12 shadow-2xl relative">
              <div className="absolute top-0 left-0 w-full h-1 bg-gradient-to-r from-[#0F172A] via-[#C5B888] to-[#0F172A]"></div>
              <h3 className="text-2xl font-bold text-[#0F172A] mb-10 font-serif">ご相談フォーム</h3>
              <form className="space-y-6">
                <div>
                  <label className="block text-[10px] font-bold text-slate-400 uppercase tracking-widest mb-3">御社名 / お名前</label>
                  <input type="text" className="w-full px-5 py-4 bg-[#F8F9FA] border border-slate-200 focus:border-[#C5B888] focus:ring-1 focus:ring-[#C5B888] outline-none transition-all text-[#0F172A]" placeholder="株式会社 〇〇" />
                </div>
                <div>
                  <label className="block text-[10px] font-bold text-slate-400 uppercase tracking-widest mb-3">メールアドレス</label>
                  <input type="email" className="w-full px-5 py-4 bg-[#F8F9FA] border border-slate-200 focus:border-[#C5B888] focus:ring-1 focus:ring-[#C5B888] outline-none transition-all text-[#0F172A]" placeholder="info@example.com" />
                </div>
                <div>
                  <label className="block text-[10px] font-bold text-slate-400 uppercase tracking-widest mb-3">ご相談内容</label>
                  <textarea rows="5" className="w-full px-5 py-4 bg-[#F8F9FA] border border-slate-200 focus:border-[#C5B888] focus:ring-1 focus:ring-[#C5B888] outline-none transition-all text-[#0F172A]" placeholder="お問い合わせ内容をご記入ください"></textarea>
                </div>
                <button type="button" className="w-full py-5 bg-[#0F172A] hover:bg-[#1E293B] text-[#C5B888] font-bold tracking-[0.2em] transition-all flex items-center justify-center gap-3 mt-4">
                  送信する
                  <ArrowRight size={18} />
                </button>
              </form>
            </div>
          </div>
        </div>
      </section>

      {/* Footer */}
      <footer className="bg-black text-slate-500 py-16 border-t border-white/5">
        <div className="container mx-auto px-6 flex flex-col items-center">
          <div className="mb-8 w-14 h-14 border border-slate-800 text-[#C5B888] flex items-center justify-center font-serif font-bold text-xl tracking-widest">AAA</div>
          <p className="text-[10px] mb-10 text-center leading-loose max-w-lg tracking-wider">
            Global Talent for Japan (SSW & Engineers) | Educational & Training Services<br/>
            Support for Sending Organizations | Overseas Business Expansion Support
          </p>
          <div className="flex justify-center space-x-10 text-[10px] font-bold tracking-[0.2em] mb-10">
            <a href="#" className="hover:text-[#C5B888] transition-colors">PRIVACY POLICY</a>
            <a href="#" className="hover:text-[#C5B888] transition-colors">COMPANY PROFILE</a>
          </div>
          <p className="text-[10px] opacity-30 uppercase tracking-[0.3em]">&copy; 2026 All Asia Agency. All Rights Reserved.</p>
        </div>
      </footer>
    </div>
  );
};

export default App;
