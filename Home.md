Welcome to the 1-Confer-ncia-Nacional-do-Turismo wiki!
import React, { useState } from 'react';
import { 
  Palmtree, 
  Map, 
  MapPinned, 
  Compass, 
  FileCheck, 
  ChevronRight, 
  Info,
  Calendar,
  TentTree,
  FileText,
  Gavel,
  ClipboardList
} from 'lucide-react';

const App = () => {
  const [activeStep, setActiveStep] = useState(0);

  const govColors = {
    blue: "#113264",      // Azul Marinho (Principal)
    green: "#009541",     // Verde Bandeira
    yellow: "#FFDF00",    // Amarelo Ouro
    red: "#E4032E",       // Vermelho (Barra Institucional)
    lightBlue: "#00AEEF", // Azul Turquesa (Destaque MTur)
    gray: "#F1F5F9"
  };

  const steps = [
    {
      id: 1,
      title: "Fase Interna e Atos Normativos",
      date: "Dez/2025 - 28/02/2026",
      subtitle: "Planejamento e Aprovação",
      icon: <FileText className="w-6 h-6" />,
      color: govColors.blue,
      textColor: "text-white",
      description: "Início dos ritos administrativos para viabilização da Conferência, incluindo a fundamentação técnica e jurídica.",
      details: [
        "Elaboração e conclusão da Nota Técnica pela ASPADI.",
        "Submissão da proposta às áreas internas do MTur.",
        "Consolidação das contribuições internas.",
        "Aprovação final pelo Ministro até 28/02/2026.",
        "Liberação e publicação do Decreto Presidencial."
      ]
    },
    {
      id: 2,
      title: "Estruturação Metodológica",
      date: "Março - Abril / 2026",
      subtitle: "Organização Técnica",
      icon: <ClipboardList className="w-6 h-6" />,
      color: govColors.lightBlue,
      textColor: "text-white",
      description: "Fase de definição de como a conferência será executada e contratação de parceiros técnicos especializados.",
      details: [
        "Contratação de empresa/instituição para metodologia (Flacso, OEI e/ou CDS/UnB).",
        "Elaboração do Documento Base para os debates.",
        "Redação do Regimento Interno da Conferência.",
        "Criação dos Manuais de Participação e identidade visual."
      ]
    },
    {
      id: 3,
      title: "Etapas Municipais e Regionais",
      date: "Maio - Julho / 2026",
      subtitle: "Voz das Localidades",
      icon: <MapPinned className="w-6 h-6" />,
      color: govColors.green,
      textColor: "text-white",
      description: "Mobilização nos destinos turísticos para colher propostas que reflitam a realidade de cada polo regional.",
      details: [
        "Realização de fóruns municipais e intermunicipais.",
        "Discussão do Documento Base nas instâncias locais.",
        "Eleição de delegados para as etapas estaduais."
      ]
    },
    {
      id: 4,
      title: "Etapas Estaduais e Distrital",
      date: "Agosto - Outubro / 2026",
      subtitle: "Consolidação por Unidade da Federação",
      icon: <Map className="w-6 h-6" />,
      color: govColors.yellow,
      textColor: "text-[#113264]",
      description: "Sistematização das demandas regionais em nível estadual para levar propostas maduras à Brasília.",
      details: [
        "Conferências Estaduais coordenadas pelas Secretarias Estaduais.",
        "Aprovação do Caderno de Propostas de cada UF.",
        "Eleição da Delegação Estadual para a Etapa Nacional."
      ]
    },
    {
      id: 5,
      title: "Etapa Nacional",
      date: "2ª Semana de Dezembro / 2026",
      subtitle: "Plenária em Brasília",
      icon: <Compass className="w-6 h-6" />,
      color: govColors.lightBlue,
      textColor: "text-white",
      description: "Encontro final com delegados de todo o país para votar as diretrizes do novo Plano Nacional de Turismo.",
      details: [
        "Plenária deliberativa nacional.",
        "Aprovação das diretrizes estratégicas para o setor.",
        "Entrega do relatório final ao Governo Federal."
      ]
    },
    {
      id: 6,
      title: "Resultados e Implementação",
      date: "Janeiro / 2027 em diante",
      subtitle: "Execução do Plano",
      icon: <Gavel className="w-6 h-6" />,
      color: govColors.blue,
      textColor: "text-white",
      description: "Integração do resultado da Conferência nas políticas públicas efetivas do Ministério do Turismo.",
      details: [
        "Publicação do Relatório Final da Conferência.",
        "Atualização do Plano Nacional de Turismo.",
        "Aplicação das diretrizes no PPA e orçamento ministerial."
      ]
    }
  ];

  const ColorBar = ({ className = "" }) => (
    <div className={`flex w-full h-1.5 ${className}`}>
      <div style={{ backgroundColor: govColors.green }} className="flex-1"></div>
      <div style={{ backgroundColor: govColors.yellow }} className="flex-1"></div>
      <div style={{ backgroundColor: govColors.blue }} className="flex-1"></div>
      <div style={{ backgroundColor: govColors.red }} className="flex-1"></div>
      <div style={{ backgroundColor: govColors.lightBlue }} className="flex-1"></div>
    </div>
  );

  return (
    <div className="min-h-screen bg-slate-50 p-4 md:p-8 font-sans text-[#113264]">
      <div className="max-w-6xl mx-auto">
        
        {/* Header Institucional */}
        <header className="flex flex-col items-center mb-12">
          <ColorBar className="max-w-xs mb-6" />
          
          <div className="text-center">
            <h1 className="text-3xl md:text-5xl font-black uppercase tracking-tighter leading-none mb-2">
              1ª Conferência Nacional <br/>
              <span style={{ color: govColors.lightBlue }}>do Turismo</span>
            </h1>
            <p className="font-bold text-sm tracking-[0.2em] text-slate-500 mt-4 uppercase">
              Brasil • Ao lado do povo Brasileiro
            </p>
          </div>
        </header>

        {/* Timeline Desktop (Ajustada para 6 passos) */}
        <div className="hidden lg:block mb-16 relative pt-4">
          <div className="absolute top-[52px] left-0 w-full h-1 bg-slate-200 z-0"></div>
          <div className="flex justify-between relative z-10 px-4">
            {steps.map((step, index) => (
              <button
                key={step.id}
                onClick={() => setActiveStep(index)}
                className={`flex flex-col items-center w-40 transition-all duration-300 ${activeStep === index ? 'scale-105' : 'opacity-40 hover:opacity-100'}`}
              >
                <div 
                  className={`w-14 h-14 rounded-full flex items-center justify-center shadow-lg transition-all border-4 border-white`}
                  style={{ 
                    backgroundColor: activeStep === index ? step.color : '#cbd5e1', 
                    color: activeStep === index ? (step.id === 4 ? '#113264' : 'white') : '#64748b' 
                  }}
                >
                  {step.icon}
                </div>
                <div className="text-center mt-3 px-1">
                  <h3 className="text-[9px] font-black uppercase leading-tight min-h-[2.5rem]">
                    {step.title}
                  </h3>
                  <div className="mt-1 text-[8px] font-bold py-0.5 px-2 bg-white border border-slate-200 rounded inline-block text-slate-500">
                    {step.date}
                  </div>
                </div>
              </button>
            ))}
          </div>
        </div>

        {/* Card de Conteúdo Principal */}
        <div className="bg-white rounded-2xl shadow-2xl overflow-hidden border border-slate-100">
          <ColorBar />
          <div className="p-8 md:p-14">
            <div className="flex flex-col md:flex-row gap-12">
              <div className="flex-1">
                <div className="flex items-center gap-5 mb-8">
                  <div 
                    className="p-5 rounded-2xl shadow-xl"
                    style={{ backgroundColor: steps[activeStep].color, color: steps[activeStep].textColor }}
                  >
                    {steps[activeStep].icon}
                  </div>
                  <div>
                    <span className="text-slate-400 font-bold uppercase tracking-widest text-[10px]">
                      ETAPA {steps[activeStep].id} • {steps[activeStep].subtitle}
                    </span>
                    <h2 className="text-2xl md:text-3xl font-black leading-none mt-1 uppercase">
                      {steps[activeStep].title}
                    </h2>
                  </div>
                </div>

                <div className="flex items-center gap-3 mb-8 bg-slate-50 py-3 px-6 rounded-full w-fit">
                  <Calendar size={18} style={{ color: govColors.lightBlue }} />
                  <span className="font-black text-xs uppercase tracking-wide">{steps[activeStep].date}</span>
                </div>

                <p className="text-slate-600 text-lg md:text-xl leading-relaxed mb-10">
                  {steps[activeStep].description}
                </p>

                <div className="bg-slate-50 rounded-2xl p-6 md:p-8 border border-slate-100">
                  <h4 className="font-black uppercase text-[10px] tracking-[0.2em] mb-6 flex items-center gap-2 text-slate-400">
                    <Info size={16} style={{ color: govColors.lightBlue }} />
                    Processos e Documentação
                  </h4>
                  <ul className="grid gap-3">
                    {steps[activeStep].details.map((item, i) => (
                      <li key={i} className="flex items-center gap-4 text-slate-700 bg-white p-4 rounded-xl shadow-sm border border-slate-100 transition-transform hover:translate-x-1">
                        <div className="w-2 h-2 rounded-full" style={{ backgroundColor: steps[activeStep].color }}></div>
                        <span className="font-bold text-sm">{item}</span>
                      </li>
                    ))}
                  </ul>
                </div>
              </div>

              {/* Navegação Lateral */}
              <div className="md:w-64 flex flex-col gap-4">
                <div className="flex flex-col gap-2">
                  <button 
                    disabled={activeStep === 0}
                    onClick={() => setActiveStep(prev => prev - 1)}
                    className="group flex items-center justify-between px-6 py-5 rounded-xl border-2 border-slate-200 font-black text-xs tracking-widest transition-all hover:bg-slate-50 disabled:opacity-30"
                  >
                    <ChevronRight size={18} className="rotate-180 group-hover:-translate-x-1 transition-transform" /> 
                    ANTERIOR
                  </button>
                  <button 
                    disabled={activeStep === steps.length - 1}
                    onClick={() => setActiveStep(prev => prev + 1)}
                    className="group flex items-center justify-between px-6 py-5 rounded-xl text-white font-black text-xs tracking-widest shadow-lg transition-all hover:brightness-110 disabled:opacity-30"
                    style={{ backgroundColor: govColors.blue }}
                  >
                    PRÓXIMO 
                    <ChevronRight size={18} className="group-hover:translate-x-1 transition-transform" />
                  </button>
                </div>

                <div className="mt-8 p-6 rounded-2xl border-2 border-dashed border-slate-200 bg-slate-50/50">
                  <Palmtree size={32} style={{ color: govColors.green }} className="mb-4" />
                  <p className="text-[11px] font-bold leading-relaxed text-slate-500 uppercase tracking-tight">
                    Fase administrativa crucial para o sucesso da conferência nacional.
                  </p>
                </div>
              </div>
            </div>
          </div>
        </div>

        {/* Timeline Mobile */}
        <div className="lg:hidden mt-8 flex flex-col gap-2">
          {steps.map((step, index) => (
            <button
              key={step.id}
              onClick={() => setActiveStep(index)}
              className={`flex items-center p-5 rounded-2xl transition-all border-2 ${activeStep === index ? 'bg-white shadow-xl' : 'bg-slate-50 border-transparent opacity-60'}`}
              style={{ borderColor: activeStep === index ? step.color : 'transparent' }}
            >
              <div 
                className="w-10 h-10 rounded-xl flex items-center justify-center text-white mr-4 flex-shrink-0"
                style={{ backgroundColor: activeStep === index ? step.color : '#cbd5e1' }}
              >
                {step.icon}
              </div>
              <div className="text-left">
                <div className="text-[9px] font-black text-slate-400 uppercase tracking-tighter">{step.date}</div>
                <div className="font-black text-sm uppercase">{step.title}</div>
              </div>
            </button>
          ))}
        </div>

        {/* Footer Institucional */}
        <footer className="mt-20 flex flex-col items-center gap-10 pb-12">
          <div className="flex flex-col items-center">
             <span className="text-5xl font-black tracking-tighter mb-1" style={{ color: govColors.blue }}>BRASIL</span>
             <ColorBar className="max-w-[240px]" />
             <span className="text-[10px] font-bold tracking-[0.5em] mt-3 text-slate-400 uppercase text-center w-full">
               Ao lado do povo Brasileiro
             </span>
          </div>
          
          <div className="flex flex-col items-center gap-1 border-t border-slate-200 pt-8 w-full">
            <p className="text-[11px] font-black text-slate-400 uppercase tracking-[0.2em]">
              Ministério do Turismo
            </p>
            <p className="text-[10px] font-bold text-slate-300 uppercase tracking-[0.1em]">
              Governo Federal
            </p>
          </div>
        </footer>

      </div>
    </div>
  );
};

export default App;
