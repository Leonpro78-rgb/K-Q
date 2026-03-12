<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>King & Queen | Premium Imports</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://unpkg.com/react@18/umd/react.production.min.js"></script>
    <script src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js"></script>
    <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
    <script src="https://unpkg.com/lucide@latest"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,700;1,400&family=Inter:wght@300;400;600&display=swap');
        
        body { font-family: 'Inter', sans-serif; background-color: #09090b; color: #fafafa; }
        .font-serif { font-family: 'Playfair Display', serif; }
        
        /* Personalización de scrollbar */
        ::-webkit-scrollbar { width: 8px; }
        ::-webkit-scrollbar-track { background: #09090b; }
        ::-webkit-scrollbar-thumb { background: #454545; border-radius: 10px; }
        ::-webkit-scrollbar-thumb:hover { background: #f59e0b; }
    </style>
</head>
<body>
    <div id="root"></div>

    <script type="text/babel">
        const { useState, useEffect, useRef } = React;

        // --- ICONOS USANDO LUCIDE ---
        const Icon = ({ name, className }) => {
            const [iconHtml, setIconHtml] = useState('');
            useEffect(() => {
                if (window.lucide) {
                    const icon = window.lucide.icons[name];
                    if (icon) setIconHtml(icon.toSvg({ class: className }));
                }
            }, [name, className]);
            return <span dangerouslySetInnerHTML={{ __html: iconHtml }} />;
        };

        const WhatsAppIcon = ({ className }) => (
            <svg className={className} viewBox="0 0 24 24" fill="currentColor">
                <path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51a12.8 12.8 0 0 0-.57-.01c-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 0 1-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 0 1-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 0 1 2.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0 0 12.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 0 0 5.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 0 0-3.48-8.413Z"/>
            </svg>
        );

        const PRODUCTS = [
            { id: 1, name: 'Veuve Clicquot Brut', category: 'Champagne', price: 70, image: 'https://images.unsplash.com/photo-1599557432135-b28e515e0647?auto=format&fit=crop&q=80&w=400' },
            { id: 5, name: 'Moët & Chandon Brut', category: 'Champagne', price: 65, image: 'https://images.unsplash.com/photo-1599557432135-b28e515e0647?auto=format&fit=crop&q=80&w=400' },
            { id: 12, name: 'Dom Pérignon', category: 'Champagne', price: 280, image: 'https://images.unsplash.com/photo-1599557432135-b28e515e0647?auto=format&fit=crop&q=80&w=400' },
            { id: 14, name: 'Johnnie Walker Blue Label', category: 'Whisky', price: 250, image: 'https://images.unsplash.com/photo-1527281400683-1aae777175f8?auto=format&fit=crop&q=80&w=400' },
            { id: 15, name: 'Grey Goose 1 Litro', category: 'Vodka', price: 65, image: 'https://images.unsplash.com/photo-1614316788874-98c471015694?auto=format&fit=crop&q=80&w=400' },
        ];

        function App() {
            const [cart, setCart] = useState([]);
            const [isCartOpen, setIsCartOpen] = useState(false);
            const [selectedCategory, setSelectedCategory] = useState('Todos');
            const WHATSAPP_NUMBER = "5491141996974";

            const filteredProducts = selectedCategory === 'Todos' 
                ? PRODUCTS 
                : PRODUCTS.filter(p => p.category === selectedCategory);

            const addToCart = (product) => {
                setCart(prev => {
                    const exists = prev.find(item => item.id === product.id);
                    if (exists) return prev.map(item => item.id === product.id ? {...item, quantity: item.quantity + 1} : item);
                    return [...prev, {...product, quantity: 1}];
                });
                setIsCartOpen(true);
            };

            const getCartTotal = () => cart.reduce((t, i) => t + (i.price * i.quantity), 0);

            return (
                <div className="min-h-screen">
                    {/* NAV */}
                    <nav className="fixed w-full z-50 bg-zinc-950/90 border-b border-zinc-800 p-4">
                        <div className="max-w-7xl mx-auto flex justify-between items-center">
                            <div className="flex items-center gap-2">
                                <Icon name="Crown" className="text-amber-500 w-8 h-8" />
                                <span className="font-serif text-2xl font-bold text-amber-500">KING & QUEEN</span>
                            </div>
                            <button onClick={() => setIsCartOpen(true)} className="relative p-2">
                                <Icon name="ShoppingCart" className="text-zinc-300 w-6 h-6" />
                                {cart.length > 0 && <span className="absolute top-0 right-0 bg-amber-500 text-black rounded-full w-5 h-5 text-xs flex items-center justify-center font-bold">{cart.length}</span>}
                            </button>
                        </div>
                    </nav>

                    {/* HERO */}
                    <section className="pt-32 pb-20 px-4 text-center bg-gradient-to-b from-zinc-900 to-zinc-950">
                        <h1 className="text-5xl md:text-7xl font-serif font-bold mb-4">Elegancia en cada copa</h1>
                        <p className="text-zinc-400 text-xl max-w-2xl mx-auto">Importaciones premium para gustos exigentes.</p>
                    </section>

                    {/* PRODUCTOS */}
                    <main className="max-w-7xl mx-auto px-4 py-12">
                        <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-8">
                            {filteredProducts.map(p => (
                                <div key={p.id} className="bg-zinc-900 border border-zinc-800 rounded-lg overflow-hidden group">
                                    <img src={p.image} className="w-full h-64 object-cover group-hover:scale-105 transition-transform" />
                                    <div className="p-4">
                                        <h3 className="font-serif text-xl mb-1">{p.name}</h3>
                                        <p className="text-amber-500 font-bold text-lg">${p.price}</p>
                                        <button 
                                            onClick={() => addToCart(p)}
                                            className="w-full mt-4 bg-zinc-800 hover:bg-amber-500 hover:text-black py-2 transition-colors uppercase text-sm tracking-widest"
                                        >
                                            Agregar al Carrito
                                        </button>
                                    </div>
                                </div>
                            ))}
                        </div>
                    </main>

                    {/* FOOTER WHATSAPP */}
                    <a href={`https://wa.me/${WHATSAPP_NUMBER}`} target="_blank" className="fixed bottom-6 right-6 bg-[#25D366] p-4 rounded-full shadow-lg hover:scale-110 transition-transform">
                        <WhatsAppIcon className="w-8 h-8 text-white" />
                    </a>
                </div>
            );
        }

        const root = ReactDOM.createRoot(document.getElementById('root'));
        root.render(<App />);
    </script>
</body>
</html>
