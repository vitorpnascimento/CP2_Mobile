# Checkpoint 2 – Mobile Development & IoT – Calculadora RN

**Aluno:** Vitor Pinheiro Nascimento (RM 553693)  
**Professor:** Fernando Bastos  
**Data:** 08/10/2025  

---

## 1️⃣ Prints do Emulador

Tema Claro:
![Tema Claro](prints/tema-claro.png)

Tema Escuro:
![Tema Escuro](prints/tema-escuro.png)

Alerta – divisão por zero:
![Alerta](prints/alerta-divisao-por-zero.png)

---

## 2️⃣ Código – App.tsx

```tsx
// App.tsx
import React, { useMemo, useState } from "react";
import {
  StyleSheet,
  View,
  ScrollView,
  Text,
  TextInput,
  Button,
  Image,
  Alert,
  TouchableOpacity,
  Linking,
} from "react-native";
import { Picker } from "@react-native-picker/picker";

// Coloque uma imagem local em: ./assets/images/calculator_logo.png
const logo = require("./assets/images/calculator_logo.png");

export default function App() {
  // 2 formulários (A e B)
  const [a, setA] = useState<string>("");
  const [b, setB] = useState<string>("");

  // Pickers: operação + tema
  const [op, setOp] = useState<"soma" | "sub" | "mult" | "div">("soma");
  const [tema, setTema] = useState<"claro" | "escuro">("claro");

  // Resultado
  const [resultado, setResultado] = useState<string>("-");

  // Estilos por tema (no próprio TSX, igual às aulas)
  const S = useMemo(() => (tema === "claro" ? stylesLight : stylesDark), [tema]);

  // Utils (aceita vírgula)
  const parse = (v: string) => parseFloat(v.replace(",", "."));
  const fmt = (n: number) => (Number.isFinite(n) ? String(n).replace(".", ",") : "-");

  const calcular = () => {
    const x = parse(a);
    const y = parse(b);

    if (isNaN(x) || isNaN(y)) {
      Alert.alert("Atenção", "Preencha A e B com números válidos.");
      return;
    }
    if (op === "div" && y === 0) {
      Alert.alert("Divisão inválida", "Divisão por zero não é permitida.");
      return;
    }

    let r = 0;
    if (op === "soma") r = x + y;
    if (op === "sub") r = x - y;
    if (op === "mult") r = x * y;
    if (op === "div") r = x / y;

    setResultado(fmt(r));
  };

  const limpar = () => {
    setA("");
    setB("");
    setResultado("-");
  };

  // Atalhos (TouchableOpacity)
  const atalho = (campo: "a" | "b", valor: string) => {
    if (campo === "a") setA(valor);
    if (campo === "b") setB(valor);
  };

  return (
    <ScrollView style={S.container} contentContainerStyle={S.content}>
      {/* Header com Image e link (TouchableOpacity) */}
      <View style={S.cardHeader}>
        <Image source={logo} style={S.logo} />
        <View style={{ flex: 1 }}>
          <Text style={S.titulo}>Calculadora RN</Text>
          <Text style={S.subtitulo}>Operações básicas com estilo</Text>
          <TouchableOpacity onPress={() => Linking.openURL("https://reactnative.dev/")}>
            <Text style={S.link}>Documentação React Native</Text>
          </TouchableOpacity>
        </View>
      </View>

      {/* Form A */}
      <View style={S.card}>
        <Text style={S.rotulo}>Valor A</Text>
        <TextInput
          style={S.input}
          keyboardType="numeric"
          value={a}
          onChangeText={setA}
          placeholder="ex: 10"
          placeholderTextColor={tema === "claro" ? "#98A2B3" : "#8A97A6"}
        />
        <View style={S.chipsRow}>
          <TouchableOpacity style={S.chip} onPress={() => atalho("a", "10")}><Text style={S.chipTxt}>A=10</Text></TouchableOpacity>
          <TouchableOpacity style={S.chip} onPress={() => atalho("a", "3,14")}><Text style={S.chipTxt}>A=3,14</Text></TouchableOpacity>
          <TouchableOpacity style={S.chip} onPress={() => atalho("a", "100")}><Text style={S.chipTxt}>A=100</Text></TouchableOpacity>
        </View>
      </View>

      {/* Form B */}
      <View style={S.card}>
        <Text style={S.rotulo}>Valor B</Text>
        <TextInput
          style={S.input}
          keyboardType="numeric"
          value={b}
          onChangeText={setB}
          placeholder="ex: 5"
          placeholderTextColor={tema === "claro" ? "#98A2B3" : "#8A97A6"}
        />
        <View style={S.chipsRow}>
          <TouchableOpacity style={S.chip} onPress={() => atalho("b", "5")}><Text style={S.chipTxt}>B=5</Text></TouchableOpacity>
          <TouchableOpacity style={S.chip} onPress={() => atalho("b", "0")}><Text style={S.chipTxt}>B=0</Text></TouchableOpacity>
          <TouchableOpacity style={S.chip} onPress={() => atalho("b", "2")}><Text style={S.chipTxt}>B=2</Text></TouchableOpacity>
        </View>
      </View>

      {/* Picker Operação */}
      <View style={S.card}>
        <Text style={S.rotulo}>Operação</Text>
        <View style={S.pickerWrap}>
          <Picker selectedValue={op} onValueChange={(v) => setOp(v)}>
            <Picker.Item label="Soma (A + B)" value="soma" />
            <Picker.Item label="Subtração (A - B)" value="sub" />
            <Picker.Item label="Multiplicação (A × B)" value="mult" />
            <Picker.Item label="Divisão (A ÷ B)" value="div" />
          </Picker>
        </View>
      </View>

      {/* Picker Tema */}
      <View style={S.card}>
        <Text style={S.rotulo}>Tema</Text>
        <View style={S.pickerWrap}>
          <Picker selectedValue={tema} onValueChange={(v) => setTema(v)}>
            <Picker.Item label="Claro" value="claro" />
            <Picker.Item label="Escuro" value="escuro" />
          </Picker>
        </View>
      </View>

      {/* Resultado + Botões */}
      <View style={S.card}>
        <Text style={S.rotulo}>Resultado</Text>
        <View style={S.resultBox}><Text style={S.resultTxt}>{resultado}</Text></View>

        <View style={S.btnRow}>
          <Button title="Calcular" onPress={calcular} />
          <View style={{ width: 10 }} />
          <Button title="Limpar" onPress={limpar} />
        </View>
      </View>

      <View style={{ height: 20 }} />
    </ScrollView>
  );
}

/* ====================== Stylesheet (igual às aulas) ====================== */

const base = StyleSheet.create({
  container: { flex: 1 },
  content: { padding: 12 },

  cardHeader: {
    flexDirection: "row",
    alignItems: "center",
    padding: 14,
    borderRadius: 12,
    marginBottom: 10,
    borderWidth: 1,
  },
  logo: { width: 64, height: 64, borderRadius: 12, marginRight: 12 },
  titulo: { fontSize: 18, fontWeight: "700" },
  subtitulo: { marginTop: 2 },
  link: { marginTop: 6, textDecorationLine: "underline", fontWeight: "600" },

  card: { borderRadius: 12, padding: 14, borderWidth: 1, marginBottom: 10 },

  rotulo: { fontWeight: "700", marginBottom: 6 },
  input: {
    height: 44,
    borderWidth: 1,
    borderRadius: 10,
    paddingHorizontal: 12,
    fontSize: 16,
  },

  chipsRow: { flexDirection: "row", flexWrap: "wrap", marginTop: 8 },
  chip: {
    paddingHorizontal: 10,
    paddingVertical: 6,
    borderRadius: 999,
    borderWidth: 1,
    marginRight: 6,
    marginBottom: 6,
  },
  chipTxt: { fontWeight: "600" },

  pickerWrap: { borderWidth: 1, borderRadius: 10, overflow: "hidden" },

  resultBox: {
    minHeight: 52,
    borderWidth: 1,
    borderRadius: 10,
    paddingHorizontal: 12,
    justifyContent: "center",
    marginBottom: 10,
  },
  resultTxt: { fontSize: 20, fontWeight: "700" },

  btnRow: { flexDirection: "row", marginTop: 4 },
});

const stylesLight = StyleSheet.create({
  ...base,
  container: { ...base.container, backgroundColor: "#F3F5F7" },
  cardHeader: { ...base.cardHeader, backgroundColor: "#FFFFFF", borderColor: "#E1E6EC" },
  titulo: { ...base.titulo, color: "#15202B" },
  subtitulo: { ...base.subtitulo, color: "#6B7A8C" },
  link: { ...base.link, color: "#0077CC" },

  card: { ...base.card, backgroundColor: "#FFFFFF", borderColor: "#E1E6EC" },
  rotulo: { ...base.rotulo, color: "#1E2A35" },
  input: { ...base.input, borderColor: "#E1E6EC", backgroundColor: "#FFFFFF", color: "#101828" },

  chip: { ...base.chip, backgroundColor: "#E9F6F2", borderColor: "#CDEAE1" },
  chipTxt: { ...base.chipTxt, color: "#1F8A70" },

  pickerWrap: { ...base.pickerWrap, borderColor: "#E1E6EC", backgroundColor: "#FFFFFF" },

  resultBox: { ...base.resultBox, borderColor: "#E1E6EC", backgroundColor: "#FFFFFF" },
  resultTxt: { ...base.resultTxt, color: "#15202B" },
});

const stylesDark = StyleSheet.create({
  ...base,
  container: { ...base.container, backgroundColor: "#0B0D12" },
  cardHeader: { ...base.cardHeader, backgroundColor: "#121620", borderColor: "#1f2733" },
  titulo: { ...base.titulo, color: "#EAF0FF" },
  subtitulo: { ...base.subtitulo, color: "#9FB4D9" },
  link: { ...base.link, color: "#4BA3FF" },

  card: { ...base.card, backgroundColor: "#0F141E", borderColor: "#1b2330" },
  rotulo: { ...base.rotulo, color: "#DDE8FF" },
  input: { ...base.input, borderColor: "#1b2330", backgroundColor: "#0F1623", color: "#EAF0FF" },

  chip: { ...base.chip, backgroundColor: "#14202E", borderColor: "#213244" },
  chipTxt: { ...base.chipTxt, color: "#BFD0F5" },

  pickerWrap: { ...base.pickerWrap, borderColor: "#1b2330", backgroundColor: "#0F1623" },

  resultBox: { ...base.resultBox, borderColor: "#1b2330", backgroundColor: "#0F1623" },
  resultTxt: { ...base.resultTxt, color: "#EAF0FF" },
});

```

---

## 3️⃣ Stylesheet (styles/styles.css)

```css
/* styles/styles.css
   Esse arquivo é apenas ilustrativo para o professor.
   A estilização real está no StyleSheet dentro do App.tsx.
*/

:root {
  --brand-primary: #1F8A70;
  --brand-accent: #4BA3FF;
  --bg-light: #F3F5F7;
  --text-dark: #15202B;
}

.calculadora {
  font-family: system-ui, -apple-system, Segoe UI, Roboto, sans-serif;
  color: var(--text-dark);
  background: var(--bg-light);
  border: 1px solid #e1e6ec;
  border-radius: 12px;
  padding: 12px;
}

```

---

## 4️⃣ Estrutura de Pastas

```
TESTE/
├─ App.tsx
├─ assets/
│  └─ images/
│     └─ calculator_logo.png
├─ styles/
│  └─ styles.css
├─ prints/
│  ├─ tema-claro.png
│  ├─ tema-escuro.png
│  └─ alerta-divisao-por-zero.png
```

---

## 5️⃣ Link do GitHub

(cola aqui o link do repositório que você vai subir)
