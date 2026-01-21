import { useState } from "react"; import { Card, CardContent } from "@/components/ui/card"; import { Button } from "@/components/ui/button"; import { Input } from "@/components/ui/input"; import { PlusCircle, Trash2, Wallet } from "lucide-react"; import { motion } from "framer-motion";

export default function OrganizacaoFinanceira() { const [items, setItems] = useState([ { id: 1, descricao: "Salário", valor: 3000 }, { id: 2, descricao: "Aluguel", valor: -1200 }, ]);

const total = items.reduce((acc, item) => acc + Number(item.valor), 0);

const addItem = () => { setItems([...items, { id: Date.now(), descricao: "", valor: 0 }]); };

const updateItem = (id, field, value) => { setItems(items.map(item => item.id === id ? { ...item, [field]: value } : item)); };

const removeItem = (id) => { setItems(items.filter(item => item.id !== id)); };

return ( <div className="min-h-screen bg-gradient-to-br from-zinc-900 via-zinc-800 to-black text-white p-6"> <motion.h1 initial={{ opacity: 0, y: -20 }} animate={{ opacity: 1, y: 0 }} className="text-3xl font-bold mb-6 flex items-center gap-2"> <Wallet className="w-8 h-8" /> Organização Financeira Premium </motion.h1>

<Card className="bg-zinc-900/80 border-zinc-700 rounded-2xl shadow-xl">
    <CardContent className="p-6">
      <h2 className="text-xl font-semibold mb-4">Planilha Financeira Editável</h2>

      <div className="space-y-3">
        {items.map(item => (
          <div key={item.id} className="grid grid-cols-12 gap-2 items-center">
            <Input
              className="col-span-6 bg-zinc-800 border-zinc-700"
              placeholder="Descrição"
              value={item.descricao}
              onChange={e => updateItem(item.id, "descricao", e.target.value)}
            />
            <Input
              type="number"
              className="col-span-4 bg-zinc-800 border-zinc-700"
              placeholder="Valor"
              value={item.valor}
              onChange={e => updateItem(item.id, "valor", e.target.value)}
            />
            <Button variant="ghost" className="col-span-2 text-red-400" onClick={() => removeItem(item.id)}>
              <Trash2 />
            </Button>
          </div>
        ))}
      </div>

      <Button onClick={addItem} className="mt-4 flex gap-2">
        <PlusCircle /> Adicionar Linha
      </Button>
    </CardContent>
  </Card>

  <Card className="mt-6 bg-zinc-900/80 border-zinc-700 rounded-2xl shadow-xl">
    <CardContent className="p-6">
      <h2 className="text-xl font-semibold mb-2">Resumo Financeiro</h2>
      <p className="text-lg">Saldo Total:</p>
      <p className={`text-3xl font-bold ${total >= 0 ? "text-emerald-400" : "text-red-400"}`}>
        R$ {total.toFixed(2)}
      </p>
    </CardContent>
  </Card>
</div>

); }
