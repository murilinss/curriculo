# curriculo
'use client'

import { useState, useEffect } from 'react'
import { FileText, Download, Star, Check, Briefcase, GraduationCap, User, Zap, ArrowLeft } from 'lucide-react'

interface FormData {
  nome: string
  cargo: string
  experiencias: string
  habilidades: string
  formacao: string
  estilo: 'formal' | 'moderno' | 'criativo'
}

interface CurriculoGerado {
  nome: string
  cargo: string
  resumo: string
  experiencias: string[]
  habilidades: string[]
  formacao: string[]
  estilo: 'formal' | 'moderno' | 'criativo'
}

export default function CurriculoFlash() {
  const [currentPage, setCurrentPage] = useState<'home' | 'form' | 'result' | 'success'>('home')
  const [formData, setFormData] = useState<FormData>({
    nome: '',
    cargo: '',
    experiencias: '',
    habilidades: '',
    formacao: '',
    estilo: 'moderno'
  })
  const [curriculoGerado, setCurriculoGerado] = useState<CurriculoGerado | null>(null)
  const [isGenerating, setIsGenerating] = useState(false)
  const [isPremium, setIsPremium] = useState(false)
  const [downloadCount, setDownloadCount] = useState(0)

  // Verificar se há parâmetros de sucesso do Stripe na URL
  useEffect(() => {
    const urlParams = new URLSearchParams(window.location.search)
    if (urlParams.get('success') === 'true') {
      setIsPremium(true)
      setCurrentPage('success')
    }
  }, [])

  const gerarCurriculo = async () => {
    setIsGenerating(true)
    
    // Simulação de geração com IA (em produção, seria uma chamada real para API)
    await new Promise(resolve => setTimeout(resolve, 2000))
    
    const resumos = {
      formal: `Profissional ${formData.cargo.toLowerCase()} com sólida experiência e competências técnicas comprovadas. Busco oportunidades para aplicar meus conhecimentos e contribuir para o crescimento organizacional, sempre focado em resultados e excelência operacional.`,
      moderno: `${formData.cargo} inovador(a) e orientado(a) a resultados, com expertise em tecnologias atuais e metodologias ágeis. Apaixonado(a) por desafios e sempre em busca de soluções criativas que agreguem valor ao negócio.`,
      criativo: `Profissional ${formData.cargo.toLowerCase()} com visão estratégica e pensamento fora da caixa. Combino criatividade com execução técnica para entregar projetos únicos e impactantes que superam expectativas.`
    }
    
    const curriculo: CurriculoGerado = {
      nome: formData.nome,
      cargo: formData.cargo,
      resumo: resumos[formData.estilo],
      experiencias: formData.experiencias.split('\n').filter(exp => exp.trim()),
      habilidades: formData.habilidades.split(',').map(hab => hab.trim()).filter(hab => hab),
      formacao: formData.formacao.split('\n').filter(form => form.trim()),
      estilo: formData.estilo
    }
    
    setCurriculoGerado(curriculo)
    setIsGenerating(false)
    setCurrentPage('result')
  }

  const baixarPDF = () => {
    if (!isPremium && downloadCount >= 1) {
      alert('Você já utilizou seu download gratuito. Faça upgrade para downloads ilimitados!')
      return
    }
    
    // Incrementar contador apenas se não for premium
    if (!isPremium) {
      setDownloadCount(prev => prev + 1)
    }
    
    // Solução compatível para download/impressão
    window.print()
  }

  const resetar = () => {
    setCurrentPage('home')
    setFormData({
      nome: '',
      cargo: '',
      experiencias: '',
      habilidades: '',
      formacao: '',
      estilo: 'moderno'
    })
    setCurriculoGerado(null)
  }

  const abrirStripe = () => {
    window.open('https://buy.stripe.com/test_5kQ00j6MS9le9VoceO1B600', '_blank')
  }

  // Página de Sucesso do Pagamento
  if (currentPage === 'success') {
    return (
      <div className="min-h-screen bg-gradient-to-br from-green-50 to-blue-50 flex items-center justify-center">
        <div className="max-w-md mx-auto bg-white rounded-2xl shadow-xl p-8 text-center">
          <div className="bg-green-100 w-20 h-20 rounded-full flex items-center justify-center mx-auto mb-6">
            <Check className="h-10 w-10 text-green-600" />
          </div>
          <h1 className="text-2xl font-bold text-gray-900 mb-4">Pagamento Confirmado!</h1>
          <p className="text-gray-600 mb-6">
            Parabéns! Você agora tem acesso premium com todos os modelos de currículo e downloads ilimitados.
          </p>
          <button
            onClick={() => setCurrentPage('home')}
            className="w-full bg-blue-600 hover:bg-blue-700 text-white font-semibold py-3 px-6 rounded-lg transition-colors"
          >
            Começar a usar Premium
          </button>
        </div>
      </div>
    )
  }

  // Página Inicial
  if (currentPage === 'home') {
    return (
      <div className="min-h-screen bg-gradient-to-br from-slate-50 to-blue-50">
        {/* Header */}
        <header className="bg-white shadow-sm border-b">
          <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-4">
            <div className="flex items-center justify-between">
              <div className="flex items-center space-x-2">
                <FileText className="h-8 w-8 text-blue-600" />
                <div>
                  <h1 className="text-2xl font-bold text-gray-900 font-inter">CurrículoFlash</h1>
                  <p className="text-xs text-gray-500">by Fluxora Hub</p>
                </div>
              </div>
              <div className="hidden sm:flex items-center space-x-4">
                <span className={`text-sm px-3 py-1 rounded-full ${isPremium ? 'bg-green-100 text-green-800' : 'bg-gray-100 text-gray-600'}`}>
                  {isPremium ? 'Premium' : 'Gratuito'}
                </span>
                {!isPremium && (
                  <button 
                    onClick={abrirStripe}
                    className="bg-blue-600 text-white px-4 py-2 rounded-lg text-sm font-medium hover:bg-blue-700 transition-colors"
                  >
                    Premium R$9,90
                  </button>
                )}
              </div>
            </div>
          </div>
        </header>

        {/* Hero Section */}
        <main className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12 sm:py-20">
          <div className="text-center">
            <div className="flex justify-center mb-8">
              <div className="flex items-center space-x-4 text-blue-600">
                <Briefcase className="h-12 w-12 opacity-20" />
                <FileText className="h-16 w-16" />
                <GraduationCap className="h-12 w-12 opacity-20" />
              </div>
            </div>
            
            <h2 className="text-4xl sm:text-6xl font-bold text-gray-900 mb-6 font-inter">
              CurrículoFlash
            </h2>
            
            <p className="text-xl sm:text-2xl text-gray-600 mb-12 max-w-3xl mx-auto">
              Seu currículo pronto em <span className="text-blue-600 font-semibold">10 segundos</span>
            </p>

            <button
              onClick={() => setCurrentPage('form')}
              className="bg-blue-600 hover:bg-blue-700 text-white text-lg font-semibold px-8 py-4 rounded-xl shadow-lg hover:shadow-xl transform hover:scale-105 transition-all duration-200 inline-flex items-center space-x-2"
            >
              <Zap className="h-5 w-5" />
              <span>Criar meu currículo agora</span>
            </button>

            {/* Features */}
            <div className="grid grid-cols-1 sm:grid-cols-3 gap-8 mt-16 max-w-4xl mx-auto">
              <div className="text-center p-6">
                <div className="bg-blue-100 w-16 h-16 rounded-full flex items-center justify-center mx-auto mb-4">
                  <Zap className="h-8 w-8 text-blue-600" />
                </div>
                <h3 className="font-semibold text-gray-900 mb-2">Rápido</h3>
                <p className="text-gray-600 text-sm">Currículo pronto em segundos</p>
              </div>
              
              <div className="text-center p-6">
                <div className="bg-green-100 w-16 h-16 rounded-full flex items-center justify-center mx-auto mb-4">
                  <Check className="h-8 w-8 text-green-600" />
                </div>
                <h3 className="font-semibold text-gray-900 mb-2">Profissional</h3>
                <p className="text-gray-600 text-sm">Formatação perfeita</p>
              </div>
              
              <div className="text-center p-6">
                <div className="bg-purple-100 w-16 h-16 rounded-full flex items-center justify-center mx-auto mb-4">
                  <Download className="h-8 w-8 text-purple-600" />
                </div>
                <h3 className="font-semibold text-gray-900 mb-2">Download</h3>
                <p className="text-gray-600 text-sm">PDF pronto para baixar</p>
              </div>
            </div>
          </div>
        </main>

        {/* Footer */}
        <footer className="bg-gray-900 text-white py-8 mt-20">
          <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
            <p className="text-gray-400">© 2024 Fluxora Hub - Seu hub de soluções digitais. Todos os direitos reservados.</p>
            <p className="text-gray-400 mt-2">
              <a href="#" className="hover:text-white transition-colors">Contato</a>
            </p>
          </div>
        </footer>
      </div>
    )
  }

  // Página do Formulário
  if (currentPage === 'form') {
    return (
      <div className="min-h-screen bg-gray-50">
        <header className="bg-white shadow-sm border-b">
          <div className="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 py-4">
            <div className="flex items-center justify-between">
              <div className="flex items-center space-x-2">
                <FileText className="h-6 w-6 text-blue-600" />
                <h1 className="text-xl font-bold text-gray-900 font-inter">CurrículoFlash</h1>
              </div>
              <button
                onClick={() => setCurrentPage('home')}
                className="text-gray-600 hover:text-gray-900 text-sm flex items-center space-x-1"
              >
                <ArrowLeft className="h-4 w-4" />
                <span>Voltar</span>
              </button>
            </div>
          </div>
        </header>

        <main className="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 py-8">
          <div className="bg-white rounded-xl shadow-lg p-6 sm:p-8">
            <div className="text-center mb-8">
              <h2 className="text-2xl font-bold text-gray-900 mb-2">Conte-nos sobre você</h2>
              <p className="text-gray-600">Preencha os campos abaixo e nossa IA criará seu currículo perfeito</p>
            </div>

            <form className="space-y-6">
              <div className="grid grid-cols-1 sm:grid-cols-2 gap-6">
                <div>
                  <label className="block text-sm font-medium text-gray-700 mb-2">
                    Nome completo *
                  </label>
                  <input
                    type="text"
                    value={formData.nome}
                    onChange={(e) => setFormData({...formData, nome: e.target.value})}
                    className="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent"
                    placeholder="Seu nome completo"
                  />
                </div>

                <div>
                  <label className="block text-sm font-medium text-gray-700 mb-2">
                    Cargo desejado *
                  </label>
                  <input
                    type="text"
                    value={formData.cargo}
                    onChange={(e) => setFormData({...formData, cargo: e.target.value})}
                    className="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent"
                    placeholder="Ex: Desenvolvedor Frontend"
                  />
                </div>
              </div>

              <div>
                <label className="block text-sm font-medium text-gray-700 mb-2">
                  Experiências anteriores
                </label>
                <textarea
                  value={formData.experiencias}
                  onChange={(e) => setFormData({...formData, experiencias: e.target.value})}
                  rows={4}
                  className="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent"
                  placeholder="Descreva suas experiências profissionais (uma por linha)&#10;Ex: Desenvolvedor na Empresa X - 2 anos&#10;Analista na Empresa Y - 1 ano"
                />
              </div>

              <div>
                <label className="block text-sm font-medium text-gray-700 mb-2">
                  Habilidades principais
                </label>
                <input
                  type="text"
                  value={formData.habilidades}
                  onChange={(e) => setFormData({...formData, habilidades: e.target.value})}
                  className="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent"
                  placeholder="Separe por vírgulas: JavaScript, React, Node.js, etc."
                />
              </div>

              <div>
                <label className="block text-sm font-medium text-gray-700 mb-2">
                  Formação acadêmica
                </label>
                <textarea
                  value={formData.formacao}
                  onChange={(e) => setFormData({...formData, formacao: e.target.value})}
                  rows={3}
                  className="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent"
                  placeholder="Descreva sua formação (uma por linha)&#10;Ex: Bacharelado em Ciência da Computação - UFMG&#10;Curso Técnico em Informática - CEFET"
                />
              </div>

              <div>
                <label className="block text-sm font-medium text-gray-700 mb-2">
                  Estilo do currículo
                </label>
                <div className="grid grid-cols-1 sm:grid-cols-3 gap-4">
                  {(['formal', 'moderno', 'criativo'] as const).map((estilo) => (
                    <label key={estilo} className="relative">
                      <input
                        type="radio"
                        name="estilo"
                        value={estilo}
                        checked={formData.estilo === estilo}
                        onChange={(e) => setFormData({...formData, estilo: e.target.value as any})}
                        className="sr-only"
                        disabled={!isPremium && estilo !== 'moderno'}
                      />
                      <div className={`p-4 border-2 rounded-lg cursor-pointer text-center transition-all relative ${
                        formData.estilo === estilo 
                          ? 'border-blue-500 bg-blue-50 text-blue-700' 
                          : 'border-gray-300 hover:border-gray-400'
                      } ${!isPremium && estilo !== 'moderno' ? 'opacity-50' : ''}`}>
                        <div className="font-medium capitalize">{estilo}</div>
                        <div className="text-sm text-gray-500 mt-1">
                          {estilo === 'formal' && 'Clássico e conservador'}
                          {estilo === 'moderno' && 'Limpo e atual'}
                          {estilo === 'criativo' && 'Diferenciado e único'}
                        </div>
                        {!isPremium && estilo !== 'moderno' && (
                          <div className="absolute top-2 right-2">
                            <Star className="h-4 w-4 text-yellow-500" />
                          </div>
                        )}
                      </div>
                    </label>
                  ))}
                </div>
                {!isPremium && (
                  <p className="text-sm text-gray-500 mt-2">
                    <Star className="h-4 w-4 inline text-yellow-500" /> Estilos Formal e Criativo disponíveis no Premium
                  </p>
                )}
              </div>

              <div className="pt-6">
                <button
                  type="button"
                  onClick={gerarCurriculo}
                  disabled={!formData.nome || !formData.cargo || isGenerating}
                  className="w-full bg-blue-600 hover:bg-blue-700 disabled:bg-gray-400 text-white font-semibold py-4 px-6 rounded-lg transition-colors flex items-center justify-center space-x-2"
                >
                  {isGenerating ? (
                    <>
                      <div className="animate-spin rounded-full h-5 w-5 border-b-2 border-white"></div>
                      <span>Gerando seu currículo...</span>
                    </>
                  ) : (
                    <>
                      <Zap className="h-5 w-5" />
                      <span>Gerar Currículo com IA</span>
                    </>
                  )}
                </button>
              </div>
            </form>
          </div>
        </main>
      </div>
    )
  }

  // Página de Resultado
  if (currentPage === 'result' && curriculoGerado) {
    const estiloClasses = {
      formal: 'bg-white border-gray-200',
      moderno: 'bg-white border-blue-200',
      criativo: 'bg-gradient-to-br from-purple-50 to-pink-50 border-purple-200'
    }

    return (
      <div className="min-h-screen bg-gray-50">
        <header className="bg-white shadow-sm border-b print:hidden">
          <div className="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 py-4">
            <div className="flex items-center justify-between">
              <div className="flex items-center space-x-2">
                <FileText className="h-6 w-6 text-blue-600" />
                <h1 className="text-xl font-bold text-gray-900 font-inter">CurrículoFlash</h1>
              </div>
              <div className="flex items-center space-x-4">
                <button
                  onClick={baixarPDF}
                  className="bg-blue-600 hover:bg-blue-700 text-white px-4 py-2 rounded-lg font-medium flex items-center space-x-2"
                >
                  <Download className="h-4 w-4" />
                  <span>Baixar PDF</span>
                </button>
                <button
                  onClick={resetar}
                  className="text-gray-600 hover:text-gray-900"
                >
                  Novo Currículo
                </button>
              </div>
            </div>
          </div>
        </header>

        <main className="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 py-8">
          <div className="grid grid-cols-1 lg:grid-cols-3 gap-8">
            {/* Currículo Gerado */}
            <div className="lg:col-span-2">
              <div className={`rounded-xl shadow-lg p-8 print:shadow-none print:rounded-none border-2 ${estiloClasses[curriculoGerado.estilo]}`}>
                <div className="space-y-6">
                  {/* Cabeçalho */}
                  <div className={`text-center pb-6 ${curriculoGerado.estilo === 'formal' ? 'border-b border-gray-300' : curriculoGerado.estilo === 'moderno' ? 'border-b border-blue-300' : 'border-b border-purple-300'}`}>
                    <h1 className={`text-3xl font-bold mb-2 ${curriculoGerado.estilo === 'criativo' ? 'text-purple-900' : 'text-gray-900'}`}>
                      {curriculoGerado.nome}
                    </h1>
                    <p className={`text-xl font-medium ${curriculoGerado.estilo === 'formal' ? 'text-gray-700' : curriculoGerado.estilo === 'moderno' ? 'text-blue-600' : 'text-purple-600'}`}>
                      {curriculoGerado.cargo}
                    </p>
                  </div>

                  {/* Resumo */}
                  <div>
                    <h2 className={`text-lg font-bold mb-3 flex items-center ${curriculoGerado.estilo === 'criativo' ? 'text-purple-900' : 'text-gray-900'}`}>
                      <User className={`h-5 w-5 mr-2 ${curriculoGerado.estilo === 'formal' ? 'text-gray-600' : curriculoGerado.estilo === 'moderno' ? 'text-blue-600' : 'text-purple-600'}`} />
                      Resumo Profissional
                    </h2>
                    <p className="text-gray-700 leading-relaxed">{curriculoGerado.resumo}</p>
                  </div>

                  {/* Experiências */}
                  {curriculoGerado.experiencias.length > 0 && (
                    <div>
                      <h2 className={`text-lg font-bold mb-3 flex items-center ${curriculoGerado.estilo === 'criativo' ? 'text-purple-900' : 'text-gray-900'}`}>
                        <Briefcase className={`h-5 w-5 mr-2 ${curriculoGerado.estilo === 'formal' ? 'text-gray-600' : curriculoGerado.estilo === 'moderno' ? 'text-blue-600' : 'text-purple-600'}`} />
                        Experiência Profissional
                      </h2>
                      <div className="space-y-3">
                        {curriculoGerado.experiencias.map((exp, index) => (
                          <div key={index} className={`border-l-2 pl-4 ${curriculoGerado.estilo === 'formal' ? 'border-gray-300' : curriculoGerado.estilo === 'moderno' ? 'border-blue-200' : 'border-purple-200'}`}>
                            <p className="text-gray-700">{exp}</p>
                          </div>
                        ))}
                      </div>
                    </div>
                  )}

                  {/* Habilidades */}
                  {curriculoGerado.habilidades.length > 0 && (
                    <div>
                      <h2 className={`text-lg font-bold mb-3 flex items-center ${curriculoGerado.estilo === 'criativo' ? 'text-purple-900' : 'text-gray-900'}`}>
                        <Star className={`h-5 w-5 mr-2 ${curriculoGerado.estilo === 'formal' ? 'text-gray-600' : curriculoGerado.estilo === 'moderno' ? 'text-blue-600' : 'text-purple-600'}`} />
                        Habilidades
                      </h2>
                      <div className="flex flex-wrap gap-2">
                        {curriculoGerado.habilidades.map((hab, index) => (
                          <span key={index} className={`px-3 py-1 rounded-full text-sm font-medium ${
                            curriculoGerado.estilo === 'formal' ? 'bg-gray-100 text-gray-800' :
                            curriculoGerado.estilo === 'moderno' ? 'bg-blue-100 text-blue-800' :
                            'bg-purple-100 text-purple-800'
                          }`}>
                            {hab}
                          </span>
                        ))}
                      </div>
                    </div>
                  )}

                  {/* Formação */}
                  {curriculoGerado.formacao.length > 0 && (
                    <div>
                      <h2 className={`text-lg font-bold mb-3 flex items-center ${curriculoGerado.estilo === 'criativo' ? 'text-purple-900' : 'text-gray-900'}`}>
                        <GraduationCap className={`h-5 w-5 mr-2 ${curriculoGerado.estilo === 'formal' ? 'text-gray-600' : curriculoGerado.estilo === 'moderno' ? 'text-blue-600' : 'text-purple-600'}`} />
                        Formação Acadêmica
                      </h2>
                      <div className="space-y-3">
                        {curriculoGerado.formacao.map((form, index) => (
                          <div key={index} className={`border-l-2 pl-4 ${curriculoGerado.estilo === 'formal' ? 'border-gray-300' : curriculoGerado.estilo === 'moderno' ? 'border-blue-200' : 'border-purple-200'}`}>
                            <p className="text-gray-700">{form}</p>
                          </div>
                        ))}
                      </div>
                    </div>
                  )}
                </div>
              </div>
            </div>

            {/* Sidebar com Upgrade */}
            <div className="print:hidden">
              {!isPremium ? (
                <div className="bg-white rounded-xl shadow-lg p-6">
                  <div className="text-center">
                    <div className="bg-gradient-to-r from-purple-500 to-pink-500 w-16 h-16 rounded-full flex items-center justify-center mx-auto mb-4">
                      <Star className="h-8 w-8 text-white" />
                    </div>
                    <h3 className="text-lg font-bold text-gray-900 mb-2">Upgrade para Premium</h3>
                    <p className="text-gray-600 text-sm mb-4">
                      Acesse todos os modelos de currículo e downloads ilimitados
                    </p>
                    
                    <div className="bg-gray-50 rounded-lg p-4 mb-4">
                      <div className="text-2xl font-bold text-gray-900">R$ 9,90</div>
                      <div className="text-sm text-gray-600">compra única</div>
                    </div>

                    <ul className="text-left space-y-2 mb-6 text-sm">
                      <li className="flex items-center">
                        <Check className="h-4 w-4 text-green-500 mr-2" />
                        <span>Acesso a todos os modelos de currículo</span>
                      </li>
                      <li className="flex items-center">
                        <Check className="h-4 w-4 text-green-500 mr-2" />
                        <span>Downloads ilimitados em PDF</span>
                      </li>
                      <li className="flex items-center">
                        <Check className="h-4 w-4 text-green-500 mr-2" />
                        <span>Estilos Formal, Moderno e Criativo</span>
                      </li>
                    </ul>

                    <button 
                      onClick={abrirStripe}
                      className="w-full bg-gradient-to-r from-purple-500 to-pink-500 hover:from-purple-600 hover:to-pink-600 text-white font-semibold py-3 px-4 rounded-lg transition-all"
                    >
                      Fazer Upgrade Agora
                    </button>

                    {downloadCount >= 1 && (
                      <div className="mt-4 p-3 bg-orange-50 border border-orange-200 rounded-lg">
                        <p className="text-sm text-orange-800">
                          Você já utilizou seu download gratuito. Faça upgrade para downloads ilimitados!
                        </p>
                      </div>
                    )}
                  </div>
                </div>
              ) : (
                <div className="bg-green-50 border border-green-200 rounded-xl p-6">
                  <div className="text-center">
                    <div className="bg-green-100 w-16 h-16 rounded-full flex items-center justify-center mx-auto mb-4">
                      <Check className="h-8 w-8 text-green-600" />
                    </div>
                    <h3 className="text-lg font-bold text-green-900 mb-2">Conta Premium Ativa</h3>
                    <p className="text-green-700 text-sm mb-4">
                      Você tem acesso completo a todos os recursos!
                    </p>
                    
                    <ul className="text-left space-y-2 text-sm text-green-700">
                      <li className="flex items-center">
                        <Check className="h-4 w-4 text-green-600 mr-2" />
                        <span>Todos os modelos disponíveis</span>
                      </li>
                      <li className="flex items-center">
                        <Check className="h-4 w-4 text-green-600 mr-2" />
                        <span>Downloads ilimitados</span>
                      </li>
                      <li className="flex items-center">
                        <Check className="h-4 w-4 text-green-600 mr-2" />
                        <span>Suporte prioritário</span>
                      </li>
                    </ul>
                  </div>
                </div>
              )}
            </div>
          </div>
        </main>

        {/* Footer */}
        <footer className="bg-gray-900 text-white py-6 mt-12 print:hidden">
          <div className="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
            <p className="text-gray-400 text-sm">© 2024 Fluxora Hub - Seu hub de soluções digitais. Todos os direitos reservados.</p>
          </div>
        </footer>
      </div>
    )
  }

  return null
}
